---
name: unit-test-writer
description: Java/Maven 多模块项目批量单元测试编排技能。负责模块扫描、文件级并行分发、集中编译测试、错误解析路由。当需要为一个或多个 Maven 模块批量编写单元测试时使用
---

## 适用场景
- 为 Maven 多模块项目的模块编写批量单元测试
- 为单个模块内的多个源文件并行编写测试
- 已有部分测试，需要补充其余文件的测试

## 编排协议

### Phase 0: 前置准备（Sisyphus 直接执行）
```bash
mvn install -DskipTests -T 1C
```
目的：将所有模块产物装入 ~/.m2/repository，使每个模块可以独立编译。
失败处理：如果有模块编译不过，修复源码编译问题后再继续。

### Phase 1: 模块扫描（并行 explore agent）
触发 explore agent 扫描目标模块:
- parent pom.xml 的 <modules> 列表（如果是多模块）
- 每个目标模块的 src/main/java/ 下所有 public 类
- 每个模块的 JUnit 版本（4 还是 5）
- 已有测试文件列表（src/test/java/）
- 2-3 个现有测试文件路径（作为风格参考）
- 测试相关的 Maven 依赖（Mockito/AssertJ/Spring Test 版本）

输出格式:
```json
{
  "modules": [{
    "name": "module-a",
    "junit": "5",
    "dependencies": ["mockito-core 5.x", "assertj-core 3.x"],
    "files_to_test": [
      {"className": "FooService", "sourcePath": "src/main/java/com/example/FooService.java"},
      {"className": "BarService", "sourcePath": "src/main/java/com/example/BarService.java"}
    ],
    "existing_tests": ["src/test/java/com/example/FooServiceTest.java"],
    "style_refs": ["src/test/java/com/example/FooServiceTest.java"]
  }]
}
```

### Phase 2: 并行写入（test-author × N）
为每个待测文件分发一个 test-author subagent:
- 一个 agent 负责一个文件
- 批次大小: MAX_CONCURRENT = 5（同时最多 5 个 agent）
- 每个 agent 无 bash 权限，只写不编译
- 记录每个 agent 的 session_id（ses_XXX）建立 className → session 映射

批次处理:
```
files = [F1, F2, ..., F20]  // 20 个文件
batch_size = 5
for batch in chunks(files, batch_size):
    tasks = [dispatch_author(f) for f in batch]  // 并行
    wait_all(tasks)  // 等本批全部完成
    // 继续下一批
```

收集每个 agent 的输出，建立映射:
```
session_map = {
    "FooService": "ses_abc123",
    "BarService": "ses_def456",
    ...
}
```

### Phase 3: 集中编译（Sisyphus 直接执行）
对每个有新测试的模块:
```bash
mvn test-compile -pl <module> -q
```

编译成功的标准: exit code 0，无 [ERROR] 输出。

### Phase 4: 编译错误路由（test-author 续追）
如果 Phase 3 编译失败，解析 Maven 编译器输出:
```
[ERROR] /path/src/test/java/com/example/BarServiceTest.java:[42,17]
  错误信息...
```

解析规则:
- 文件路径 → 提取类名（BarServiceTest → BarService）
- 行号和错误信息 → 组装修复指令

路由:
```
for error in compile_errors:
    className = extract_class(error.filepath)  // BarServiceTest → BarService
    session = session_map[className]
    task(
        task_id=session,
        prompt=f"""
        编译错误，修复你的测试文件:
        文件: {error.filepath}
        行号: {error.line}
        错误: {error.message}
        修复后用 LSP 自检确认 0 error。
        """
    )
```

重试上限: 编译-修复最多 3 轮。超过 3 轮仍未通过的文件，标注 "MANUAL_FIX_NEEDED" 并跳过。

### Phase 5: 集中测试（Sisyphus 直接执行）
编译全部通过后:
```bash
# 只跑本次新写的测试类，避免被已有失败测试干扰
mvn test -pl <module> -Dtest="FooServiceTest,BarServiceTest,BazServiceTest" -q
```

-Dtest 语法:
- 单个: -Dtest=FooServiceTest
- 多个: -Dtest=FooServiceTest,BarServiceTest
- 通配: -Dtest="*ServiceTest"
- 全部: 不加 -Dtest

### Phase 6: 测试失败路由（test-author 续追）
解析 Surefire 报告: target/surefire-reports/*.txt 或 *.xml

从 XML 报告提取:
- testcase classname（如 com.example.BarServiceTest）
- testcase name（方法名）
- failure/error 的 type 和 message

路由:
```
for failure in test_failures:
    className = extract_class(failure.classname)
    session = session_map[className]
    task(
        task_id=session,
        prompt=f"""
        测试失败，修复:
        类: {failure.classname}
        方法: {failure.method}
        错误类型: {failure.errorType}
        错误信息: {failure.errorMessage}

        可能原因:
        1. 测试断言期望值不对 → 修正断言
        2. mock 设置不完整 → 补充 mock
        3. 被测代码真有 bug → 不要改源码，在测试中标注 @DisplayName 注明预期行为

        修复后用 LSP 自检，确认 0 error。
        """
    )
```

重试上限: 测试-修复最多 3 轮。

### Phase 7: 验收汇报
全量测试:
```bash
mvn test -pl <module> -q
```

输出最终报告:
```
=========================================
模块: module-a
=========================================
文件            编译  测试结果          备注
-----------------------------------------
FooServiceTest  OK    12 passed         -
BarServiceTest  OK    8 passed          -
BazServiceTest  OK    5 passed, 1 fail  已修 1 轮通过
QuxServiceTest  FAIL  -                 MANUAL_FIX_NEEDED (3轮未通过)

汇总: 25 passed, 0 failed, 1 skipped
覆盖率: 行 82% / 分支 67%（如有 jacoco）
=========================================
```

## Maven 编译器错误输出解析

格式:
```
[ERROR] <filepath>:[line,col] <message>
```

正则提取:
```
/\[ERROR\]\s+(.+\.java):\[(\d+),(\d+)\]\s+(.+)/
```
group(1) = filepath
group(2) = line
group(3) = column
group(4) = message

## Surefire XML 报告解析

文件: target/surefire-reports/TEST-<fully.qualified.ClassName>.xml

结构:
```xml
<testsuite name="..." tests="12" failures="1" errors="0" skipped="0">
  <testcase classname="com.example.BarServiceTest" name="shouldReturnX()" time="0.023"/>
  <testcase classname="com.example.BarServiceTest" name="shouldThrowOnNull()" time="0.001">
    <failure type="org.opentest4j.AssertionFailedError">
      expected: <true> but was: <false>
      at com.example.BarServiceTest.shouldThrowOnNull(BarServiceTest.java:38)
    </failure>
  </testcase>
</testsuite>
```

提取:
- testcase name → 方法名
- failure type → 异常类型
- failure text → 错误详情（含行号）

## 被测代码 Bug 处理协议

当 agent 发现测试失败是因为源码逻辑错误（而非测试本身写错）时:

1. 不修改 src/main/java/
2. 在测试方法上标注:
   @DisplayName("BUG: FooService.process(null) 抛 NPE 而非返回空列表")
   @Disabled("等待源码修复: 见 BUG-XXX")
3. 在汇报中列入"发现的潜在 Bug"清单

## Session 映射表（核心数据结构）

Sisyphus 维护一张映射表，贯穿整个流程:

```typescript
interface SessionMap {
  [className: string]: {
    sessionId: string;        // "ses_abc123"
    sourcePath: string;       // "src/main/java/.../FooService.java"
    testPath: string;         // "src/test/java/.../FooServiceTest.java"
    status: 'writing' | 'compile_error' | 'test_error' | 'done' | 'manual_fix';
    compileRetryCount: number;
    testRetryCount: number;
    methodsTested: number;
    lastError?: string;
  }
}
```

每次编译/测试后更新这张表，用于路由和最终汇报。
