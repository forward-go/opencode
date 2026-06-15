---
description: 为 Maven 模块批量编写单元测试（文件级并行）
agent: build
---

为 Maven 模块批量编写单元测试。

参数: $ARGUMENTS
- 格式: <模块名> [文件1,文件2,...]
- 模块名必填，文件列表可选（为空则扫描全部 public 类）

示例:
  /test-module module-a
  /test-module module-a FooService,BarService

执行流程（严格按序）:

1. 前置: 确认依赖产物已安装
   运行 mvn install -DskipTests -T 1C（如果还没做过）

2. 扫描: 用 explore agent 扫描目标模块，获取待测文件清单
   - 如果指定了文件列表，只测这些文件
   - 如果未指定，扫描所有没有对应 Test 文件的 public 类
   - 确认 JUnit 版本和测试依赖
   - 将清单展示给我确认

3. 并行写入: 为每个文件分发 test-author subagent（只写不编译）
   - 每批最多 5 个并行
   - 每个 agent 用 LSP 自检后汇报
   - 记录每个 agent 的 session_id 建立 className → session 映射

4. 集中编译: 所有 agent 写完后
   mvn test-compile -pl <模块名> -q
   - 解析编译错误，按文件路由给对应 agent 修复（用 task_id 续追）
   - 最多重试 3 轮，超过则标注 MANUAL_FIX_NEEDED

5. 集中测试: 编译全过后
   mvn test -pl <模块名> -Dtest=<新测试类列表> -q
   - 解析 Surefire XML 报告中的失败项
   - 按测试类名路由给对应 agent 修复（用 task_id 续追）
   - 最多重试 3 轮，超过则标注 MANUAL_FIX_NEEDED

6. 验收: 汇报每个文件的编译状态、测试通过数、发现的潜在 Bug 清单
