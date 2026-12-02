---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚刚使用智能体模式构建了筛选功能。创建拉取请求前，应先在浏览器中确认功能正常。接下来连接 **Playwright MCP 服务器**，让 Copilot 操作真实浏览器测试功能，然后发布分支并创建 PR。

本练习将介绍模型上下文协议 (MCP) 如何为 Copilot 扩展工具、在工作区添加 Playwright MCP 服务器、让 Copilot 在浏览器中手动测试筛选功能，以及发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议 (MCP)？

智能体模式可以通过 MCP 连接编辑器以外的工具和服务。MCP 是 AI 智能体与外部工具通信的标准方式。MCP 服务器充当智能体与外部工具或服务之间的桥梁，为智能体提供不同的工具和资源。

![智能体模式与上下文、大语言模型及工具（包括 MCP 服务器和 VS Code 扩展提供的工具）的交互示意图](../../../_images/ex1-mcp-diagram.png)

常见服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供管理 GitHub 存储库、议题和拉取请求的 API。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化能力，例如浏览网页、填写表单和选择按钮。

GitHub 提供 [MCP 注册表](https://github.com/mcp)，帮助用户发现并参与生态系统。

> [!CAUTION]
> 使用 MCP 服务器时，应像对待项目的其他依赖项一样谨慎。使用前请仔细检查源代码、验证发布者，并考虑安全影响。只使用信任的 MCP 服务器，谨慎授予敏感资源或操作的访问权限。

## 查看 MCP 配置

`.vscode/mcp.json` 配置此 VS Code 工作区可使用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 文件中已有 `github` 服务器配置：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此配置来自项目模板，因此 Copilot 能在上一练习中读取待办议题。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需本地安装；VS Code 通过 HTTP 连接，Copilot 首次调用工具时需要使用 GitHub 进行身份验证。

## 添加 Playwright MCP 服务器

[Playwright MCP 服务器][playwright-mcp-server]可让 Copilot 操作浏览器，非常适合测试新功能。

1. 在 `.vscode/mcp.json` 中添加 `playwright` 配置，与 `github` 并列：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是**本地**服务器，VS Code 会在计算机上运行 `npx @playwright/mcp@latest` 启动它。`--headless` 参数会让 Playwright 在后台运行浏览器；Codespace 中没有桌面环境，因此需要此参数。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 运行端到端测试，因此通常已安装浏览器。如果 Copilot 报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code 会按需启动 MCP 服务器：Copilot 首次需要服务器工具时，VS Code 会启动服务器并询问你是否信任它。

1. `.vscode/mcp.json` 中的 `playwright` 配置上方会显示 **Start** 操作。选择它以立即启动服务器并确认配置正确。
2. 如果 VS Code 询问是否信任服务器，请检查配置并选择信任，以便启动服务器。

手动启动是可选步骤。若跳过，VS Code 会在下一步 Copilot 首次需要工具时启动服务器，并询问是否信任它。

## 测试筛选功能

Playwright MCP 服务器会让 Copilot 操作真实浏览器。智能体可以打开网页、导航、应用筛选并读取结果，然后总结观察内容。这样无需离开对话即可快速验证功能。

Playwright MCP 服务器会读取页面的[无障碍树][playwright-mcp-server]，而不是截图。因此，智能体会根据带标签的结构化元素（按钮、链接和列表项）进行判断，就像辅助技术一样；快速功能测试也能顺便检查部分无障碍问题。

确保服务器已连接且应用正在运行，然后让 Copilot 测试筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 启动浏览器，逐步执行测试并汇报结果。根据议题的验收标准检查报告；如果发现问题，可继续提问或让 Copilot 修复代码，再创建 PR。

> [!NOTE]
> 测试时应用必须运行在 `http://localhost:4321`。若已停止开发服务器，请在发送提示前重新启动。Copilot 首次使用 Playwright MCP 时可能需要下载浏览器；如报告缺少浏览器，请让它运行 `npx playwright install chromium` 后重试。

## 发布分支并创建拉取请求

确认功能正常后，可以发布 `filtering-vscode` 分支，让团队审查更改。

1. 在 Codespace 中打开 **Source Control** 面板并检查 Copilot 的更改。
2. 选择 **+** 暂存更改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![Source Control 面板中 Copilot 所做的更改](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish** 将分支推送到存储库。

### 创建拉取请求

可以通过 github.com 或 GitHub 命令行界面 (CLI) 创建 PR。也可以让 GitHub Copilot 查找相关议题并创建关联的 PR。

1. 打开 Copilot Chat 面板并选择 **New Chat**。
2. 在智能体下拉列表中选择 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 发送以下提示：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**，允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时，可能会提示你进行身份验证；按照提示完成操作。
5. 确认 Copilot 找到正确议题并创建 PR。
6. 选择 Copilot 提供的链接检查 PR，但**暂时不要合并**。

## 总结与后续步骤

本练习中，你了解了 MCP 如何为 Copilot 扩展工具，向工作区添加了 Playwright MCP 服务器，在浏览器中手动测试筛选功能，并发布分支和创建 PR。

你使用 MCP 服务器测试功能，但 MCP 只是扩展 Copilot 的一种方式。接下来创建[自定义智能体][next-lesson]，简化无障碍审查等专门任务。

## 资源

- [MCP 是什么，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
