---
title: "第 10 课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两项拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的连续工作流中使用了 GitHub Copilot CLI。你：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到预先创建的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中制定方法，在 Autopilot 模式中构建功能，然后在 Interactive 模式中审查。
- 使用自定义说明引导智能体，随后自定义现有 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并使用它在真实浏览器中体验筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于管理上下文、模型、共享会话和可选委托到 cloud agent 的斜杠命令。

## 交付的内容

本工作坊包含两个 PR 里程碑，分别从更新后的 `main` 创建自己的分支：

1. **星级评分：** 在游戏卡片上显示现有 `starRating`，并明确显示未评分状态。
2. **筛选和质量工作流：** 实现筛选、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，以及添加相关测试。

从规划筛选功能到创建 PR，你始终使用同一次对话和同一个分支。为简化工作坊，这些更改被整合到同一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。创建 PR 前，QA 将这些结果与需求和测试覆盖率审查结合起来。

添加的测试应弥补实际缺口；QA 运行后无需添加新测试，也可能是正确结果。授权合并前，审查代码和证据；更改代码后，重新生成受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了说明、自定义技能、创建 QA 配置并配置 MCP 服务器。可以在多个会话中复用这些自定义项，并根据团队需求调整。说明设定标准，技能描述可重复执行的任务，自定义智能体定义专业角色，MCP 服务器连接外部工具。应审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在开始构建前梳理方案；使用 **Interactive** 参与范围明确的更改过程；对于范围清晰的任务，可以使用 **Autopilot**。常规编辑可以选择响应更快的模型，复杂工作则选择能力更强的模型。

上下文与基础设施同样重要。清晰说明要构建*什么*、*为什么*构建以及*如何*构建，会显著改变输出结果。

## 继续探索

你已了解核心工作流。Copilot CLI 还有一些值得探索的功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行协调彼此独立的子任务。
- `/worktree`：隔离另一项任务的工作区。
- `/delegate`：将任务发送给 Copilot cloud agent。

## 后续步骤

提升任何工具使用能力的最好方式，就是持续使用它！把它用于生产代码、个人项目，或者那个想了很多年却一直没开始实现的小应用。把经验分享给团队，也从团队中学习。一如既往，还可以继续查阅文档。

如果想继续在终端中扩展 Tailspin Toys，可以学习可选的 [Foundry Backer Concierge 系列课程][foundry]。若想比较其他工作环境，还可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
