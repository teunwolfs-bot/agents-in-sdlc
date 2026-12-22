---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几个练习中，你让 Copilot 云智能体处理了三个不同的任务，以改进用户体验并添加功能。云智能体虽然可以异步、自主地工作，但监控任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，例如 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，你可以查看所有具有未关闭拉取请求（PR）的智能体任务，了解智能体执行的操作，也可以在会话进行期间引导它。

在本课中，你将：

- 浏览智能体页面，监控云智能体任务；
- 引导进行中的会话，请求添加其他功能。

## 场景

在让智能体创建高对比度模式后，团队意识到也可以同时添加浅色模式。既然已经在修改网站样式并添加切换功能，加入浅色模式也很合理。你将引导智能体的工作，让它同时实现浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

先查看当前分配给 Copilot 云智能体的所有任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 为代码库添加文档；
    - 生成用于修改游戏的 API；
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，其中可能包括：
    - 从存储库检出代码；
    - 为 Copilot 创建环境；
    - 设置 MCP 服务器；
    - 执行完成所分配任务的各项操作。

> [!NOTE]
> 具体列出的步骤会根据 Copilot 的工作状态和执行方式而有所不同。

4. 同时留意右侧显示的拉取请求（PR）窗格。在此可以查看 PR 和更改的文件，以便进一步监控任务。

## 引导云智能体

现在你已了解如何查看正在执行的任务，接下来请在智能体实现高对比度模式时，让它也加入浅色模式切换功能。

1. 选择正在添加高对比度模式的会话。具体标题会根据 Copilot 选用的名称和当前工作状态而有所不同。

    ![智能体控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。此时你会看到类似下面的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot 智能体页面中突出显示“Steer active session while Copilot is working”对话框的任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！它会先完成收到消息时正在执行的步骤，然后将新要求加入工作流程。

这仍然需要几分钟。你可以利用这段时间回顾目前为止学习和了解的内容。

## 总结和下一步

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这个控制中心，你可以跟踪所有正在进行和已完成的任务、审查智能体正在执行的工作，也可以调整进行中的任务范围或补充指导。

你了解了以下内容：

- 使用控制中心和智能体页面监控云智能体任务；
- 调整进行中的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来，我们将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
