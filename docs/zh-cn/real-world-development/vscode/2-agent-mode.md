---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单的应用更新，通常也需要修改多个文件并运行测试。开发者需要找到相关文件、进行修改、运行测试、调试、发现遗漏的文件并再次更新。GitHub Copilot 智能体模式可以更自主地处理这些工作：先探索项目结构，再协调修改多个文件、运行任务并修复发现的问题。

> [!NOTE]
> 智能体模式和云智能体虽然名称相似，但适用于不同场景。智能体模式在 IDE 中执行任务，可快速反馈并随时交互；云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将了解 Copilot 智能体模式如何探索项目、识别相关文件、跨界面和数据层实现功能，以及如何在合并前审查生成的更改和测试。

## 场景

随着游戏列表不断增长，你希望用户可以按类别和发行商筛选。上一个练习中已添加发行商辅助函数；现在使用 Copilot 智能体模式完成数据层、界面和测试的其余工作。

## 运行 Tailspin Toys 网站

更改之前，先了解网站当前功能。该网站是以开发者为主题的棋盘游戏众筹平台，可列出游戏并显示详细信息。它是一个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中，交互功能使用标准 DOM API 编写的小型作用域 Astro `<script>`。

1. 返回上一个练习中的 Codespace，确认当前位于 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 更新主分支并创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

5. 服务器就绪后，按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中显示的 `http://localhost:4321` 地址。在 Codespace 中，该地址会重定向到专用的 `https://<your-codespace-name>-4321.app.github.dev/` 隧道。

网站主页列出游戏标题、图像和描述；选择游戏后，会打开显示标题、描述、发行商和类别等详细信息的页面。

## 使用 Copilot 查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，以启动全新对话。不同练习所需的模式和模型可能不同；相关步骤会在需要时说明。

从模板创建项目时，系统已自动创建待办议题。让 GitHub Copilot 列出这些事项，帮助你确定优先级：

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。Agent 可自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)
2. 从可用模型中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并非推荐某一种模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此示例使用该模型，以提高体验的一致性。不过，大语言模型的输出具有概率性，建议可能与示例不同，这是正常现象。

> [!NOTE]
> Copilot 可能会使用不同的 MCP 命令，但仍应完成任务。

3. 发送以下提示，询问存储库中的待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许运行列出所有议题的命令。
5. 检查生成的议题列表和优先级。

## 检查指令文件

开始生成代码前，先查看用于提供上下文的指令文件。本练习将使用[用户界面 (UI) 指令][ui-instructions]。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看添加功能时的整体指南，包括项目架构、组件设计原则、可测试性、无障碍要求，以及针对 Astro、Tailwind CSS 和 Drizzle 的指令链接。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在目录。这样便于复用内容，将复杂指令拆分成较小的模块，并提供示例和模板。

## 实现筛选功能

完成筛选至少需要更新数据层 `src/lib/`、添加或更新筛选测试，并修改游戏列表页以添加筛选界面。Copilot 智能体模式可以执行这些任务。

1. 继续当前 Copilot 对话，或选择 **New Chat**。
2. 选择 **Add Context**、**Instructions**，再选择 `ui` 指令文件。

   ![选择 UI 指令文件](../../../_images/ex3-select-instructions-file.png)
3. 确认 Chat 视图中选择了 **Agent**，并继续使用 **Claude Sonnet 4.5**。
4. 使用以下提示，根据待办议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. 观察 Copilot 探索项目、找到数据层辅助函数、界面和测试，然后修改文件并运行测试。

   ![Copilot 正在探索项目文件](../../../_images/ex3-agent-mode-explores.png)

6. Copilot 提示运行测试时，选择 **Continue**。过程中测试可能暂时失败；Copilot 会继续迭代，直至任务完成且未发现错误。

   ![Copilot Chat 提示用户确认运行测试](../../../_images/ex3-agent-mode-run-tests.png)

7. 查看生成的代码，注意 **Keep** 和 **Undo** 控件；工作完成后，再决定是否保留更改。

   ![Copilot 智能体模式会话和建议的更改](../../../_images/ex3-agent-mode-proposed-changes.png)
8. 返回正在运行的网站，体验新功能。确认一切正常并完成代码审查后，在 Copilot Chat 窗口中选择 **Keep**。

> [!CAUTION]
> 始终审查 Copilot 或其他 AI 工具生成的代码。

## 总结与后续步骤

本练习中，你使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加了功能。你了解了智能体模式如何跨界面和数据层实现功能、探索项目并协调更改，以及如何在合并前审查生成的更改和测试。

接下来使用 Playwright MCP 服务器测试功能，并为其创建拉取请求。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
