# 从 AI Coding 到 Agent Harness

**如何让多个 AI Agent 协作开发复杂项目**

Project Hustle · 深圳 AI Friday 开发者交流

一个 Agent 写出了电池逻辑，另一个写出了玩家交互。两边都说完成时，我们还要在 Unity 里启动电动车，再按一次拆卸键。电池究竟还在不在车上？

Project Hustle 是一个用 Unity 开发的游戏项目。这里把开发中的一段真实记录拆开，介绍我们怎样让两个 Agent 并行写代码，怎样在同一台 Mac 上串行验收，以及制作人在哪一步判断体验。我们把负责分工、授权、留存证据和放行的这套本地工具与规程称为 **Agent Harness**。

**今晚先看** [三分钟讲稿](presentation/talk-3min.md) · [离线投屏 PDF](presentation/ai-friday.pdf) · [电池案例与验收记录](docs/case-study.md)

## 一块电池怎样交付

| 谁负责 | 这次实际做了什么 |
|---|---|
| 制作人 | 批准可玩目标，保留体验签收权。 |
| Codex Desktop 总控 | 先冻结接口和独立验收用例，分配两棵工作树，审阅实际改动，操作 Unity，并核对具体提交的放行资格。 |
| DeepSeek 外部 Worker | 在独占目录里直接写入电池规则和实现测试。CLI 可以创建临时文件，最终只准签入约定的两份文件。 |
| Codex 原生子 Agent | 在另一棵工作树里实现移动、键盘输入与屏幕反馈。总控看过首帧后，它又修订了一次提示的可读性。 |
| 独立验收程序 | 从实际候选提交编译并加载场景，核对用例、进程退出及证据。总控另在运行中的 Game View 送入按键，观察电池、挂点与车灯。 |

点火后实际按下拆卸键，记录显示电池仍在车上、电机仍在运行、车灯仍亮。停车、拆下再启动，记录显示缺少电池，车灯熄灭。同一候选通过 **23/23 个 EditMode 测试、5/5 个 PlayMode 测试**。两位 Worker 的执行区间重叠了 **43.810 秒**；项目没有同任务的单 Agent 对照。[输入观察、计时口径与候选复验](docs/case-study.md)

## 能力与进度快照

| 状态 | 截至 2026 年 12 月 11 日的记录 |
|---|---|
| 已实现 | 本地任务 CLI、SQLite 账本、独占工作树写租约、外部执行适配器、按候选提交运行的质量门禁。 |
| 已验证 | Harness V1.0 在 Mac 总控监督下冻结。电池灰盒完成双 Worker 交付和真实输入技术验收。后续独立的 M0 配送里程碑完成五个工作包，经制作人联合试玩签收并冻结。 |
| 项目进行中 | M1 的街区样本已技术交付。人物与车辆的联合表现候选正在等待制作人试玩；M1 整体仍在评审与开发周期内。 |
| 后续探索 | 同任务单 Agent 对照、更大规模并行、Windows 玩家实机验证。各项有独立的取证条件。 |

## 阅读路线

- **想看职责边界**，先看两条执行路径和共享 Editor 租约。[系统架构与 Mermaid 图](docs/architecture.md)
- **想迁移到自己的项目**，看派发前冻结什么、失败时保留什么、合入前重查什么。[任务协作与交付流程](docs/workflow.md)
- **想判断哪些结论可以复用**，看写文件失败、进程异常和测试覆盖边界。[局限与后续探索](docs/limitations.md)
- **准备现场讲解**，按页码与时间提示排练，投屏文件可断网使用。[演示清单](presentation/demo-checklist.md)

这个仓库提供技术交流文档、重新绘制的图和验收摘录。游戏源码、美术及原始运行档案由项目方保管。

## English summary

Project Hustle used a local agent harness to deliver a playable Unity battery interaction. One worker implemented the battery rules and a second handled player input. A Codex controller assigned separate Git worktrees, reviewed the changes and supervised a single Unity Editor. The candidate passed 23 EditMode and 5 PlayMode tests. Keyboard events in the running Game View confirmed that removing a battery while the motor was on was rejected. The recorded 43.810 seconds of overlapping worker activity demonstrate concurrency in this run. A comparable single-agent run would be needed to measure speedup. [Case study](docs/case-study.md)
