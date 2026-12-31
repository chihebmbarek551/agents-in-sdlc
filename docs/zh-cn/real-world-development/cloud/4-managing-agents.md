---
title: "第 4 课 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：自定义智能体][previous-lesson] · [下一课：迭代改进 →][next-lesson]

前几课中，你已让 Copilot 云端智能体处理了三项改进用户体验和添加功能的任务。云端智能体以异步、自主方式运行，但监控这些任务仍然很重要。

可以通过多种方式管理分配给云端智能体的任务，例如使用 GitHub.com 上的 [agents 页面][agents-page]。在这个控制中心中，可以查看所有已创建开放拉取请求 (PR) 的智能体任务、查看它们执行的操作，甚至引导正在进行的会话。

本课将学习如何：

- 使用 agents 页面监控云端智能体任务。
- 引导正在进行的会话，要求添加额外功能。

## 场景

将任务分配给智能体以创建高对比度模式后，团队意识到也可以顺便添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，此时扩展范围很合理。现在引导智能体的工作，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云端智能体任务

先查看分配给 Copilot 云端智能体的任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 为游戏修改功能生成 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成所分配任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤取决于 Copilot 当前的工作状态和采用的实现方式。

4. 同时查看右侧显示的 PR 面板，以便查看 PR 和更改的文件，进一步监控任务。

## 引导云端智能体

现在已经了解正在进行的任务，可以要求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。确切标题会根据 Copilot 使用的名称和当前工作状态而异。

   ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始实际工作。看到类似下方的消息时，就说明已开始处理。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

   ```plaintext
   实现高对比度模式的同时，也添加浅色模式。此模式也应提供一个切换开关，让用户选择所需的显示模式。
   ```

   ![agents 页面中的云端智能体任务截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会继续处理更新后的任务。收到消息时，它会先完成当前步骤，再将新请求加入工作流程。

此过程可能需要几分钟。等待时，可以回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，它是监控和引导 GitHub Copilot 云端智能体任务的中心位置。在控制中心可以跟踪所有正在进行和已完成的任务、审查智能体执行的工作，也可以引导当前会话以调整范围或补充说明。

本课中，你了解了：

- 使用控制中心和 agents 页面监控云端智能体任务。
- 引导正在进行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 参考资料

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
