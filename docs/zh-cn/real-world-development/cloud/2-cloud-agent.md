---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：自定义指令][previous-lesson]

许多组织都面临技术债务，例如尚未解决的安全问题、需要更新的旧代码，或长期搁置的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成任务后，它会创建草稿拉取请求，供开发者审查。这样可以将繁琐任务交给智能体，让开发者专注于更重要的工作。

本课将探索以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初为网站开发的承包商没有留下文档，因此团队希望为应用中所有导出的函数添加 TSDoc 注释。此外，设计团队希望改进游戏发现体验：在游戏详情页显示同类别的相关游戏，以便访客继续浏览。团队目前只需要用于验收测试的初步实现。这两项工作都可能被其他高优先级事项挤到待办队列后面，很适合交由云智能体异步处理。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像开发者一样在后台执行任务。可以通过多种方式启动任务，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿 PR 跟踪进度、准备环境并开始工作。你可以在任务进行中或完成后查看会话；方案准备好审查时，Copilot 会在 PR 中通知你。

## 明确指令和任务范围

使用 GitHub Copilot 并不意味着可以跳过思考。即使看似简单的操作，也可能包含复杂细节。因此，为云智能体[明确任务范围][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段工作、学习、试验并调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 查看本存储库中的自定义指令

之前的练习介绍了自定义指令及其作用。如果尚未查看 `.github/copilot-instructions.md`，现在可以先检查存储库中的指令文件。分配任务前先只读查看，以便之后识别指令的影响。

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将指令限定到 `**/*.test.ts` 文件。

将 **Code lacks documentation** 议题分配给云智能体后，观察生成的 PR 是否遵循这些指令，并添加 TSDoc 注释、TypeScript 约定和文件头注释。后续审查 PR 时还会再次检查。

## 设置云智能体开发环境

代码生成通常需要特定环境和设置脚本。将任务分配给 Copilot 时也一样。云智能体使用 [GitHub Actions][github-actions] 执行任务。可以通过 `.github/workflows/copilot-setup-steps.yml` 中的[专用设置工作流][setup-workflow]自定义其环境，以便提供所需的开发工具和依赖项。

本实验已预先配置该工作流，其中包括 Node.js、项目依赖项、端到端测试所需的浏览器，以及为单体 Astro 应用迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤设置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），则需要 contents: read 权限。如果设置步骤不克隆存储库，Copilot 会在步骤完成后自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

此工作流包含一个名为 `copilot-setup-steps` 的作业，会在 Copilot 开始处理 PR 前由 GitHub Actions 执行。`workflow_dispatch` 触发器可让你从存储库的 **Actions** 选项卡手动运行工作流，以便在 Copilot 启动前测试设置是否成功。

## 添加文档任务

文档常常过时或缺失，降低开发效率，也让维护代码和引入新成员变得困难。Copilot 擅长生成文档，因此很适合将这类技术债务议题交给云智能体。稍后会回来审查它的工作。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求 (PR)，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中暂时没有 PR，请等待片刻或刷新浏览器窗口。
12. 等待 Copilot 创建待办列表。

> [!NOTE]
> Copilot 可能需要几分钟才能在 PR 中显示待办列表，因为它正在创建环境（运行前面介绍的工作流）、分析项目并确定处理方式。

13. 查看 Copilot 即将完成的任务列表。
14. 向下滚动 PR 时间线，确认 Copilot 已开始处理议题。
15. 选择 **View session**。

   ![Copilot 议题分配详情](../../../_images/ex4-assign-copilot-details.png)

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新浏览器窗口，才能看到更新后的状态指示器。

16. 浏览实时会话，观察 Copilot 如何探索代码、了解当前状态、暂停思考并确定计划，然后编写代码。

整个过程可能需要几分钟。云智能体的主要优势之一是异步执行任务，让你可以把精力放在其他工作上。接下来会同时将另一个任务分配给云智能体，并开始为应用编写其他功能。

## 添加相关游戏功能

将工作分开处理，可以让你在云智能体处理一项任务时继续其他工作。现在将设计团队的相关游戏功能交给云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

   ![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

议题的第一条评论中会出现 👀，表示 Copilot 已开始处理。云智能体会像软件工程师一样工作；无需一直监控它，完成后再审查即可。接下来将学习创建和使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给 Copilot，让它异步处理技术债务、开发功能，或协助将代码迁移到其他框架。

你探索了以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

云智能体会在后台继续工作。接下来[创建并使用自定义智能体][next-lesson]。[云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用之前练习中介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
