---
title: "第 2 课 - GitHub Copilot 云端智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：自定义指令][previous-lesson]

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云端智能体可以自主执行更新代码和添加功能等任务。完成后，它会创建草稿拉取请求，供开发者审查。这样可以将繁琐任务交给智能体处理，加快开发流程，让开发者专注于更重要的工作。

本课将了解如何使用 Copilot 云端智能体：

- 自定义代码生成环境。
- 确保操作以安全的方式执行。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有留下文档，因此代码缺乏说明。团队首先希望为应用中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队希望改善游戏发现体验。他们希望每款游戏的详情页都能显示相关游戏（同类别的其他游戏），让访客继续浏览。他们暂时不需要完善的实现，只需要可用于验收测试用户体验的版本。目前这项工作会阻塞后续工作，但有其他优先级更高的议题。

这两项任务都可能被不断推迟，很适合分配给 Copilot 云端智能体。它可以异步处理任务，让开发者先处理其他工作，之后再回来审查结果并确认是否符合预期。

## 了解 GitHub Copilot 云端智能体

[GitHub Copilot 云端智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发者一样在后台执行任务。可以通过多种方式启动任务，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。任务进行期间或完成后，都可以查看 Copilot 会话。解决方案准备好审查时，Copilot 会在拉取请求中提及你。

## 明确任务范围的重要性

GitHub Copilot 并非魔法，使用它并不能省去思考。即使看似简单的操作，也可能包含复杂细节，因此要谨慎地为 Copilot 云端智能体[明确任务范围][cloud-agent-best-practices]。把它当作 AI 编程伙伴：分阶段推进、学习、试验并根据结果调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其作用。如果已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的效果；如果尚未学习，可以现在快速查看。在将工作分配给 Copilot 云端智能体前，先只读查看存储库现有的指令文件，稍后便能观察它们的影响。

在存储库的 GitHub Web 界面或正在运行的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将指令限定在 `**/*.test.ts` 文件。

下一部分将把 `Code lacks documentation` 议题分配给云端智能体。查看它生成的拉取请求时，留意 TSDoc 文档注释、TypeScript 约定和文件注释头；这些都来自上述指令文件。后续课程审查 PR 时还会再次检查这些内容。

## 设置 Copilot 云端智能体的开发环境

无论由谁编写代码，通常都需要准备特定环境并运行一些设置脚本，确保环境就绪。将任务分配给 Copilot 时也是如此，它会像软件工程师一样在环境中工作。

云端智能体使用 [GitHub Actions][github-actions] 执行任务。可以通过创建专用设置工作流自定义其环境：在 `.github/workflows/copilot-setup-steps.yml` 中配置[设置工作流][setup-workflow]，让它在智能体开始工作前运行，以安装所需开发工具和依赖项。模板已预先配置此工作流，以确保练习顺利进行。它会准备 Node.js、项目依赖项、端到端测试所需的浏览器，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的 Actions 选项卡中手动测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅授予设置步骤所需的最低权限。Copilot 会获得自己的操作令牌。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），就需要 contents: read 权限。如果未在设置步骤中克隆，Copilot 会在步骤结束后自动完成。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在都是 Astro + Drizzle/libSQL）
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

此文件与其他 GitHub 工作流类似，但有几个要点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 PR 前，GitHub Actions 会先运行此作业。
- 注意 `workflow_dispatch` 触发器。可以在存储库的 **Actions** 选项卡中手动运行工作流，验证它是否成功，而不必等待 Copilot 启动它。

## 添加文档

每个人都知道文档的重要性，但大多数项目的信息已经过时或根本缺失。这类技术债务经常无人处理，会降低效率，让代码库更难维护，也让新成员更难加入团队。Copilot 擅长编写文档，因此可以把这项工作分配给云端智能体，让它在后台生成文档。后续课程会审查它的工作。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   我们组织要求在适当情况下为函数和方法添加 TSDoc 文档注释。遗憾的是，最近的更新没有遵循这一标准。我们需要更新现有代码，在文档注释有助于说明行为的地方添加注释。
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

   ![Copilot 任务分配详情](../../../_images/ex4-assign-copilot-details.png)
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求 (PR)，其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会在 PR 中创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定处理任务的方案。

13. 查看待办事项及 Copilot 准备完成的工作。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 浏览实时会话，观察 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并制定方案，以及编写代码。

这可能需要几分钟。Copilot 云端智能体的主要优势之一是能够异步执行任务，让我们腾出时间处理其他工作。现在利用这一点，再分配一项任务，然后转而为应用编写代码、添加功能。

## 在游戏详情页添加相关游戏

如前所述，GitHub Copilot 云端智能体的一大优势是可以拆分工作：你处理一组任务时，它可以处理另一组。为设计团队添加相关游戏区域可能不需要很久，但这段时间仍可用于其他工作。现在将任务分配给 Copilot 云端智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择空白议题模板 **Blank issue**。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   我们希望在每款游戏的详情页显示相关游戏，帮助访客发现更多游戏。设计团队希望探索用户体验并进行一些验收测试。需求如下：

   - 在 `src/lib/` 中添加数据访问辅助函数，返回与指定游戏属于同一类别的其他游戏，但排除指定游戏本身。
   - 在游戏详情页显示“相关游戏”区域，并使用该辅助函数。
   - 处理某款游戏没有相关游戏的情况。
   - 为新辅助函数创建单元测试。
   - 创建 PR 前确保所有测试通过。
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，你会在议题的第一条评论旁看到 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。它的工作方式类似软件工程师，不需要持续监控；完成后再审查即可。现在可以转而创建和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云端智能体][copilot-agents]。可以将议题分配给 Copilot，让它异步处理技术债务、开发新功能，或协助将代码迁移到其他框架。

本课中，你了解了如何：

- 自定义代码生成环境。
- 确保操作以安全的方式执行。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

云端智能体正在后台处理任务，现在可以开始创建并使用自定义智能体。[Copilot 云端智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用前面模块介绍的自定义指令。

## 参考资料

- [关于 Copilot 云端智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云端智能体设置工作流最佳实践][cloud-agent-best-practices]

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
