# AI Game Dev Harness

这是 Project Hustle **已落地的 Agent Harness 工程实践展示仓库**。Codex Desktop 在 macOS 上协调多个 Agent 开发 Unity 游戏，按具体 Git 提交做独立验收。完整 Harness 实现暂不公开。这里可以查看实际游戏画面、任务契约、执行记录和验收回执。

## 最新可玩画面

![CH-03 Mac 独立包实录节选，配送员带餐上车、骑行并停车下车](media/ch03-ride-preview.gif)

**CH-03 配送员与电动车联合表现。** 上方 8 秒节选来自 Mac 独立试玩包的窗口实录。完整视频分为两段。前 19 秒在维修点取电池、装车并骑行，随后切到已有携餐存档，上车骑行、停车下车后，餐包重新出现在配送员手中。[下载 35 秒完整实录（MP4，6.4 MiB）](media/ch03-mac-gameplay.mp4?raw=true) · [双手持物近景](media/ch03-carrying.png)

<details>
<summary>查看原始骑行截图（Unity Game View，1920 × 1080）</summary>

![CH-03 运行中的游戏画面，配送员从维修点骑车驶入街道，HUD 显示电池已安装、电机已开启。](media/ch03-riding.png)

</details>

## 真实案例与核心数据

| 工作包 | 这次实际验证了什么 | 直接证据 |
|---|---|---|
| **D9 · 双 Agent 交付电池交互** | DeepSeek 写电池规则和实现测试，Codex 原生子 Agent 写移动、按键和反馈。两者执行区间重叠 **43.810 秒**。 | [完整案例](docs/case-study.md) · [实际任务契约](evidence/d9/task-contract.json) · [双 Agent 执行记录](evidence/d9/dual-agent-run.json) |
| **D9 · 候选验收** | Harness 回归 **86/86**，Unity EditMode **23/23**、PlayMode **5/5**。电机运行时拒绝拆卸，拆下电池后拒绝启动。归档交付换了提交，门禁拒绝沿用旧回执。 | [按键结果与画面](docs/case-study.md#运行中到底发生了什么) · [通过与拒绝回执](evidence/d9/quality-gates.json) |
| **CH-03 · 人车联合表现** | 最新画面来自后续的单总控工作包。EditMode **122/122**、PlayMode **10/10**，Mac 构建零错误、零警告。该候选待制作人试玩签收。 | [测试计数、截图与录像来源](evidence/ch03/capture.json) |

## 当前功能与边界

- **任务与权限。** 总控先冻结接口、独立用例和写范围。原生 Agent 与外部 Worker 分用 Git 工作树，外部 Worker 只能写入分配的模块目录，收尾时按文件清单签入。
- **执行与恢复。** SQLite 记录尝试、预算和失败原因。总控依据首败记录选择重试、原会话修复、独立诊断或暂停。
- **Unity 与验收。** 总控操作指定的 Editor，编辑、测试与构建依次取得独占租约。独立验收程序检查候选提交、测试结果和进程退出状态，集成前再次核对回执。
- **验证范围。** 双 Agent 实测覆盖一名原生执行者和一名外部执行者。43.810 秒是执行时间的交集。提速倍数还缺同任务单 Agent 对照。Windows 实机与玩家体验各需单独验收。

[系统架构](docs/architecture.md) · [协作流程](docs/workflow.md) · [证据索引与脱敏说明](evidence/README.md) · [已知局限](docs/limitations.md) · [四页分享 PDF](presentation/ai-friday.pdf)

## English summary

This repository documents an agent harness used to develop and validate a Unity game on macOS. The full implementation remains private. The D9 records show two agents delivering one battery interaction and a gate rejecting a receipt for a different commit. The screenshots and 35-second gameplay video show CH-03, a later playable candidate.
