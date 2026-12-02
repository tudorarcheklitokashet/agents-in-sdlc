---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：管理智能体][previous-lesson]

## 审查工作

在本工作坊中，你与 GitHub Copilot 一起完成了多项用户体验改进和功能开发任务：为代码添加文档、开发相关游戏功能，以及实现高对比度和浅色模式等无障碍功能。现在检查代码更改；必要时向 Copilot 提供反馈，改进其工作。

### 场景

引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们仍然需要审查生成的代码，并遵循正常的 DevOps 流程。接下来检查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提出的更改，然后再为团队启用审查。

## 安全性与 GitHub Copilot 云智能体

Copilot 云智能体会异步且自主地执行任务，因此设置了一些安全限制：

- Copilot 对存储库只有读取权限，对自身工作分支才有写入权限。
- 云智能体在 GitHub Actions 中运行，并使用独立、临时的环境。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- 默认情况下，[外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

先通过 GitHub.com 标准 PR 界面，检查 Copilot 云智能体创建的第一个 PR：为代码添加文档。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是预期行为，因为默认情况下 Copilot 对外部资源的访问受到限制，其中包括外部 MCP 服务器调用。你可以[自定义或禁用云智能体防火墙][agent-firewall]。

1. 在 github.com 上打开存储库，选择 **Pull Requests** 选项卡。
2. 打开标题类似 **Add missing documentation** 的 PR。

> [!NOTE]
> 如果 Copilot 尚未完成任务，PR 标题会带有 **[WIP]** 标记。请等待任务完成，这可能需要几分钟。

3. 选择 **Files changed** 选项卡并检查更改。

   ![拉取请求中的 Files changed 选项卡](../../../_images/shared-pr-files-changed.png)
4. 查看更新后的代码，包括新建的 TSDoc 注释和其他文档。具体更改可能有所不同。留意 TSDoc 注释、TypeScript 约定和文件头注释；这些内容来自练习 2 中查看的自定义指令文件。
5. 确认更改符合预期后，返回 **Conversation** 选项卡并向下滚动。
6. 如果看到工作流等待批准的提示，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

7. 在 PR 检查区域确认工作流已排队。单体 Astro 应用的项目检查应全部通过；这可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向过程。你可以像 @ 提及团队成员一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动新的会话来处理请求。由于结果具有非确定性，无法给出固定提示，但可以要求 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加评论并使用 **@copilot** 提及 Copilot，要求它修改生成的文档。可以使用上面的建议，也可以提出其他改进要求。
2. 选择 **View Session**，观察 Copilot 启动新会话并修改内容。
3. 选择 **Back to pull request** 返回 PR。

   ![返回拉取请求的按钮](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中会出现新提交。
5. 选择 **Files changed** 选项卡并审查更改。

可以继续迭代，直到满意为止。完成后，可将草稿 PR 标记为准备审查，并合并到主分支。

![将拉取请求转换为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为“在游戏详情页显示相关游戏”议题创建的 PR。

1. 在 GitHub.com 上打开存储库并选择 **Pull Requests** 选项卡。
2. 打开标题类似 **Show related games on the game details page** 的 PR。
3. 选择 **Files changed** 检查生成的代码。确认更改符合预期后，返回 **Conversation** 选项卡并向下滚动。
4. 如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

5. 在 PR 检查区域确认项目检查通过。此过程可能需要几分钟。
6. **可选：**在 Codespace 中手动测试相关游戏功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 **copilot/fix-8**），然后运行：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已实现相关游戏功能。你可以继续通过 PR **Conversation** 选项卡中的新评论请求改进，例如调整显示数量，或添加文件头注释和 TSDoc 注释。注意：分配该议题时，自定义指令尚未更新。

## 审查无障碍功能

最后，检查通过自定义无障碍智能体实现的功能。PR 应包含练习 3 中分配的高对比度模式，以及练习 4 中要求添加的浅色模式。

1. 在 GitHub.com 上打开存储库，选择 **Pull Requests** 选项卡。
2. 打开标题类似 **Add high contrast mode to website** 的 PR。
3. 如果 PR 仍带有 **[WIP]** 标记，请等待 Copilot 完成任务。
4. 选择 **Files changed** 检查生成的代码。
5. 检查实现时，特别留意以下内容：
   - 用于切换模式的界面组件。
   - 如何使用本地存储保留用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 确认更改符合预期后，返回 **Conversation** 选项卡。如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

7. 在 PR 检查区域确认单体 Astro 应用的项目检查通过。
8. **可选：**在 Codespace 中检出分支，启动应用并在浏览器中测试高对比度和浅色模式，确认切换正常且重新加载页面后仍保留设置。

自定义无障碍智能体帮助 Copilot 遵循无障碍最佳实践实现功能。如果发现问题或改进空间，可以像处理其他 PR 一样在评论中提及 **@copilot** 并请求更新。

## 可选练习：继续委派任务

云智能体适合处理待办事项，让你继续其他工作。可以为存储库创建更多议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体工作坊。课程中，你：

- **检查了存储库自带的自定义指令文件**，以便之后了解它们如何影响云智能体的输出。
- **将议题分配给 Copilot 云智能体**，观察它准备环境、规划并异步执行任务。
- **创建并使用自定义智能体**实现无障碍功能，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为控制中心**，监控并引导无障碍会话。
- **审查并迭代云智能体的拉取请求**，使用 `@copilot` 请求修改并批准工作流。

## 回顾与后续步骤

云智能体工作坊已完成。其他工作坊可补充本次实践：

- 🖥️ **[VS Code 工作坊](../../vscode/)**：直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 工作坊](../../cli/)**：在终端中使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接，交付两个经过审查的更改。

也可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
