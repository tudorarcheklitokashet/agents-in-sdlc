---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot 云智能体处理了三项任务，目标是改进用户体验和添加功能。云智能体可以异步、自主地工作，但仍然需要监控任务。

可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有带有未关闭拉取请求 (PR) 的智能体任务，检查执行情况，并引导正在进行的会话。

本课将完成以下任务：

- 浏览智能体页面并监控云智能体任务。
- 在会话运行期间提出额外功能要求。

## 场景

将高对比度模式任务分配给智能体后，团队决定同时添加浅色模式。网站样式和切换功能正在更新，加入浅色模式也很合适。你将引导智能体在实现高对比度模式时一并添加浅色模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务：

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表中应包含你分配给 Copilot 的任务，例如更新代码文档、生成游戏相关 API，以及为网站添加高对比度模式。
3. 选择一个正在运行的任务，检查 Copilot 执行的操作，例如检出代码、准备工作环境、设置 MCP 服务器，以及完成任务的其他步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作状态和执行方式而变化。

4. 注意右侧显示的 PR 面板。可以通过它查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

查看正在运行的任务后，让 Copilot 在实现高对比度模式时一并添加浅色模式。

1. 选择负责添加高对比度模式的会话。标题会根据 Copilot 使用的名称和当前工作状态而变化。

   ![智能体控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话完成设置并开始处理任务。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 确认 Copilot 已接收提示，并将其纳入任务流程。

## 让 Copilot 继续工作

Copilot 会在完成当前步骤后，把新增要求纳入工作流程。这可能需要几分钟，可以趁此机会回顾之前学习的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。通过此控制中心，可以跟踪正在进行和已完成的任务、审查工作，并调整进行中的任务。

你探索了以下内容：

- 使用智能体控制中心和智能体页面监控云智能体任务。
- 调整进行中的会话，以增加功能要求。

Copilot 正在完成无障碍功能。接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
