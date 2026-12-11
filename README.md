# AI Game Dev Harness

Project Hustle 在 macOS 上使用这套工具协调多个 AI Agent 开发 Unity 游戏。Codex Desktop 总控分配任务、审阅代码和操作 Unity Editor，制作人负责试玩与体验签收。本仓库记录这套工具的功能和工作流程。

## 当前功能

- 总控**按模块派发任务**，开工前确定基线提交、模块接口、可写文件和验收条件。SQLite 记录每次执行的状态、用时和剩余预算。
- Codex 原生子 Agent 与 DeepSeek 外部 Worker 在独立的 Git 工作树中**并行开发**。外部 Worker 只能写入分配的模块目录，总控核对最终文件清单后提交。
- 总控通过 MCP **操作指定的 Unity Editor**，保存场景、发送按键并采集游戏画面。编辑、测试和构建共用独占租约，依次运行。
- 验收程序**针对具体提交独立运行**，按改动选择回归测试、Unity EditMode 和 PlayMode 测试及资源检查。结果绑定完整提交 SHA，合入前再次核对。
- **任务失败后**保留首次失败的日志和改动。总控按原因选择有限重试、原会话修复、独立诊断或暂停，沿用同一任务的预算。

[系统架构](docs/architecture.md) · [协作流程](docs/workflow.md) · [验证范围与局限](docs/limitations.md)

## English summary

Project Hustle uses this local harness to coordinate AI agents working on a Unity game. A Codex controller assigns separate Git worktrees, reviews changes and supervises the Unity Editor. The harness tracks task budgets and failures in SQLite and ties independent test results to the exact Git commit under review.
