---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot cloud agent 处理了三项不同任务，重点是改善用户体验并添加功能。Cloud agent 虽然可以自主异步工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 mission control 中，可以查看所有包含未关闭拉取请求 (PR) 的智能体任务，查看它执行的操作，还可以引导正在进行的会话。

本课将：

- 浏览智能体页面，监控 cloud agent 任务。
- 引导正在进行的会话，要求添加其他功能。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到也应该添加浅色模式。既然已经开始更新网站样式并添加切换功能，将其一并实现就很合理。现在需要引导智能体，要求它同时添加浅色和高对比度模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到已分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 具体显示的步骤会根据 Copilot 工作进度和采用的方法而变化。

4. 还可以查看右侧显示的拉取请求 (PR) 面板，以便监控 PR 和已更改文件。

## 引导 cloud agent

既然已经查看正在执行的任务，接下来要求 Copilot 在实现高对比度模式的同时添加浅色模式切换开关。

1. 选择有关添加高对比度模式的会话。会话标题取决于 Copilot 使用的名称和当前工作状态。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始实际工作。看到类似下方的消息时，就表示已开始。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中 cloud agent 任务的截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认提示并将它纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！完成发送提示时正在执行的步骤后，它会将新请求纳入工作流程。

和之前一样，这需要几分钟。此时可以暂停一下，回顾迄今为止学到和体验的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，它是监控和引导 GitHub Copilot cloud agent 任务的中心枢纽。借助此 mission control，可以跟踪所有正在进行和已完成的任务、审查执行情况，并重定向正在运行的任务以调整范围或提供更多指导。

本课学习了：

- 使用 mission control 和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话，要求添加其他功能。

Copilot 正在完成无障碍功能的工作。接下来将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
