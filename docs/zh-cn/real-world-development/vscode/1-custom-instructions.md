---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。若任务需要按特定方式完成，或 Copilot 需要了解背景信息，就要确保它可以访问这些上下文。[指令文件][instruction-files]是为代码生成提供此类指导的重要方式。

本练习将：

- 了解存储库自定义指令和按路径限定的指令文件如何为 Copilot 提供项目上下文、编码指南和文档标准。
- 在当前指令下生成筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成代码如何遵循新标准。
- 将指令更新和筛选功能的数据切片提交到 `main`，以便 Copilot 在下一练习中使用更新后的指南。

> [!CAUTION]
> 生成的代码可能不完全遵循设置的标准。Copilot 的输出具有概率性。本练习的重点是观察更新指令前后的行为趋势，而不是逐字逐句匹配输出。

## 指令文件

### 场景

Tailspin Toys 的开发实践指南包括：数据层始终需要单元测试；界面采用深色模式并具有现代感；代码应包含 TSDoc 文档注释；每个文件开头应添加说明文件用途的注释块。通过指令文件，让 Copilot 按照这些实践完成任务。

### 自定义指令

自定义指令为 Copilot 提供上下文和偏好，帮助它理解编码风格和要求。可以指定编码约定、库以及注释风格，也可以为整个存储库或特定文件类型创建指令。

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot，应包含适用于大多数请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指南。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时会读取存储库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。Copilot 还支持 AGENTS.md 和 CLAUDE.md 等其他标准。

### 管理指令文件的最佳实践

- 将 `copilot-instructions.md` 用于项目级指导，例如项目简介、结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件和数据层）或任务提供指令。
- 使用自然语言，保持指南清晰，并提供代码示例。

指令文件没有唯一的正确写法，可以通过试验找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的指令文件。项目中已有针对[界面更新][ui-instructions]和 [Astro][astro-instructions] 等任务的指令。Copilot 也可以帮助生成指令文件：VS Code 中可使用 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中可使用 `/init`。如需模板，可浏览包含指令文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义指令文件

项目中包含一个核心 `copilot-instructions.md` 文件，以及一组适用于不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开它们。

1. 打开 `.github/copilot-instructions.md`，查看项目简介、**Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。
2. 浏览 `.github/instructions` 文件夹，查看 Astro、Drizzle 数据层、测试等指令。
3. 打开 `.github/instructions/unit-tests.instructions.md`。顶部的 `applyTo` 字段指定适用文件，例如匹配 `**/*.test.ts` 的 TypeScript 测试文件。
4. 查看该文件针对项目单元测试的具体指令。
5. 打开 `.github/instructions/drizzle.instructions.md` 并查看底部链接。它会指向其他指令文件和项目现有文件；路径相对于该指令文件，而不是存储库根目录。

> [!NOTE]
> `.github/copilot-instructions.md` 中的 **Code formatting requirements** 部分尚未要求添加代码文档。接下来会添加 TSDoc 注释和文件头注释的要求。

## 创建更改分支

1. 返回上一个练习中的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，以启动全新对话。不同练习所需的模式和模型可能不同；相关步骤会在需要时说明。

先使用当前指令文件发送提示。稍后更新指令，再次发送相同提示，比较结果。

1. 关闭之前练习遗留的编辑器标签页，避免 Copilot 获取不必要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，以便 Copilot 应用文件更改。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数及其测试。
6. 注意生成的辅助函数是带类型的函数，以 `db` 客户端为第一个参数，并返回带类型的发行商数组；这是 `.github/instructions/drizzle.instructions.md`（适用于 `src/lib/*.ts`）中的数据层约定。
7. 注意生成的代码**缺少** TSDoc 文档注释和文件头注释。

> [!CAUTION]
> Copilot 的输出具有概率性，即使没有明确要求，也可能添加文档注释。这没有问题；本练习的重点仍是观察添加指令后行为的一致性变化。

## 添加存储库级标准

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（通常接近第 27 行）。
3. 在现有标准下方添加以下内容：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存文件。

> [!TIP]
> `.github/copilot-instructions.md` 适合放置整个存储库通用的标准；`*.instructions.md` 则适用于特定语言、文件类型或任务。刚添加的文档注释规则属于项目级标准。

## 再次运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清空对话上下文。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 关注正确的文件。
3. 重新发送之前使用的相同提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 检查生成的文件是否新增了说明用途的注释块，例如：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 检查函数是否新增了 TSDoc 注释，例如：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用到真实代码中；下一练习会在此基础上继续。

## 提交并推送指令和更改

指令文件与存储库中的其他文件一样，通过源代码管理维护。提交并推送分支：

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
2. 运行以下命令，确认指令更新和辅助函数更改均已保存：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot 为辅助函数基础所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他相关更改（例如测试），也要暂存这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求并将其关联到待办列表中的文档标准议题。Copilot 可以使用项目中已连接的 GitHub 工具查找议题、创建用于关闭该议题的 PR，然后合并 PR。

> [!NOTE]
> 这是第一次让 Copilot 代表你操作 GitHub。项目模板已配置 GitHub 工具，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按照提示完成操作。后续练习会介绍这种连接方式（模型上下文协议）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认智能体选择器中已选择 **Agent**。
3. 让 Copilot 查找与更新指令文件相关的议题，并从当前分支创建 PR，说明指令更新和新的发行商辅助函数基础：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. 如果 Copilot 请求 **Allow** 以代表你执行 GitHub 操作，请检查命令并酌情选择 **Allow**。
5. PR 创建后，使用以下提示要求 Copilot 合并 PR，并将本地分支切回 `main`：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. 如果 Copilot 请求 **Allow** 以执行 GitHub 操作和 shell 命令，请检查命令并酌情选择 **Allow**。

你已借助 GitHub Copilot 创建并合并了拉取请求。

## 总结与后续步骤

本练习中，你了解了 Copilot 如何读取项目指令，并在 VS Code 中使用 Copilot Chat 完成以下任务：

- 发送代码生成提示，观察 Copilot 在**现有指令**下生成的内容。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成的代码如何遵循新标准。
- 将指令更新和辅助函数基础提交到 `main`，以便下一练习可以继续使用。

接下来，在[智能体模式][next-lesson]中应用这些指令，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
