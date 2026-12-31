---
title: "第 2 课 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试。开发者通常需要找到所有相关文件、进行更改、运行测试、调试、发现遗漏的文件，再继续修改。这个过程可能很繁琐。

Copilot 智能体模式可以帮助处理这些工作。它在 IDE 中自主探索项目结构、修改相关文件、运行测试，并自动修复发现的问题。现在来了解如何使用智能体模式为网站添加功能。

> [!NOTE]
> 智能体模式和云端智能体虽然名称相似，但适用于不同场景。智能体模式在 IDE 中执行任务，可快速反馈并随时交互。云端智能体则像团队中的同事一样异步工作，通过议题和拉取请求与你协作。

本课将学习如何：

- 使用 Copilot 智能体模式探索项目、识别相关文件并协调更改。
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现功能。
- 在合并到代码库前审查 Copilot 生成的更改和测试。

## 场景

游戏列表不断扩大，因此需要支持按类别和发行方筛选。上一课已添加发行方辅助函数；现在将使用 Copilot 智能体模式完成数据层、UI 和测试的其余工作。

## 运行 Tailspin Toys 网站

进行更改前，先探索 Tailspin Toys 网站，了解现有功能。

这是一个采用开发者主题的棋盘游戏众筹平台，可显示游戏列表和详情。网站是一个 Astro 应用，会在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有独立后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中，交互功能则通过使用标准 DOM API 的小型、限定作用域的 Astro `<script>` 添加。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。请在 GitHub Codespace 中按以下步骤运行：

1. 返回 Codespace。上一课结束时应已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 创建并切换到筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，会显示类似以下内容的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否要打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后在终端中选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost 链接时，系统会自动将你重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 的私有隧道，网站服务器正在其中运行。

### 浏览网站

网站运行后，可以探索其功能：

- **主页**：显示棋盘游戏列表，包括标题、图片和说明。
- **游戏详情页**：选择游戏后会打开详情页，其中包含标题、说明、发行方和类别等信息。

## 让 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新的对话。不同练习的模式和模型选择可能不同；相关步骤会在需要时说明。

网站初始版本可以正常运行，但还可以添加新功能。先查看待办事项。使用模板创建项目时，系统已自动创建一组议题；让 GitHub Copilot 显示这些议题。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。Agent 智能体可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未偏好某一种模型。编写本工作坊时使用了 Claude Sonnet 4.5，因此将它列在操作说明中，希望生成结果相对一致。由于大型语言模型具有概率性，你可能会看到与说明不同的建议。这完全正常，也是预期情况。

> [!NOTE]
> Copilot 可能会使用不同的 MCP 命令，但仍应能够完成任务。

3. 发送以下提示，让 Copilot 查看议题待办事项：

   ```plaintext
   请显示我的 GitHub 存储库中的待办事项，并根据对用户最有用的程度帮助我确定优先级。
   ```

4. 选择 **Continue**，运行列出所有议题的命令。
5. 查看生成的议题列表。

Copilot 还会根据它认为对用户最有用的程度为事项排序。

## 查看指令文件

让智能体生成代码前，先查看用于提供工作上下文的指令文件。项目中的[用户界面 (UI) 指令][ui-instructions]说明了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看整体指南，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍原则。
   - 指向各类文件专用指令的链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以复用指令、将复杂指南拆分成较小文件，并提供示例和模板。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## 实现筛选功能

要完成筛选功能，至少需要对应用进行三项更改：

- 在数据层 (`src/lib/`) 中添加或完善其余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，添加筛选 UI。

合并前还需要运行并通过测试。Copilot 智能体模式可以协助完成这些任务。

1. 继续当前 Copilot 对话，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图中仍选中 **Agent**。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，让 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   请根据待办事项中相关 GitHub 议题的需求，更新网站以支持按发行方和类别筛选。上一课已添加发行方辅助函数；完成其余数据层、UI 和测试时，请保留并酌情完善已有工作。完成前确保所有测试均已通过。服务器已经在运行，无需重新启动。
   ```

6. 观察 Copilot 探索项目并查找相关文件，包括数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。过程中编辑器可能会显示 **Keep** 和 **Undo** 按钮。Copilot 完成后，每项更改都会提供 **Keep** 或 **Undo** 选项；工作进行时无需提前选择。

7. 按 Copilot 的提示选择 **Continue**，运行测试。

   ![Copilot Chat 面板请求用户确认运行测试的屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会出现停顿，甚至有测试暂时失败。这是正常的。Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务且不再发现错误。

   ![Copilot 智能体模式完整聊天会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 始终要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回网站所在的浏览器，试用新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本课介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能。你已了解如何：

- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现功能。
- 使用 Copilot 智能体模式探索项目、识别相关文件并协调更改。
- 在合并到代码库前审查 Copilot 智能体模式生成的更改和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为更改创建拉取请求。

### 额外探索：实现分页

游戏列表不断增加后，需要实现分页。使用本课学到的方法，让 Copilot 更新网站以添加分页。考虑以下事项：

- 遵循现有最佳实践，包括使用已有指令文件。
- 确定分页方式，例如是否允许用户选择每页大小，还是使用固定值。
- 编写提示时提供所需指导，帮助 Copilot 按预期实现功能。
- 根据需要与 GitHub Copilot 反复迭代，补充上下文并要求修改。这是正常的协作流程。

## 参考资料

- [Copilot 的 ask、edit 和 agent 模式：用途及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
