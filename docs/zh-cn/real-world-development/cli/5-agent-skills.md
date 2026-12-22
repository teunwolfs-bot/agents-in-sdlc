---
title: "课程 5 - 自定义并使用 quality-checks 技能"
description: "查看现有的 quality-checks 技能、自定义其报告格式，并用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码不仅仅是写代码。我们已经手动验证代码能否正常运行，也使用指令文件确保其遵循标准。那么测试、lint 和持续集成（CI）的其他工作该如何处理？

这类任务适合使用**智能体技能**！技能可以帮助 Copilot 了解如何正确执行这些操作。

在本课中，你将：

- 查看现有的 `quality-checks` 技能；
- 自定义其结果报告格式；
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望改进报告，让结果更容易阅读。

## 指令、脚本和资源

智能体技能将可复用的任务指令、可执行脚本和辅助资源打包在一起，供智能体按需加载。技能的核心是一个以技能名称命名的文件夹，其中包含名为 `SKILL.md` 的 Markdown 文件。Markdown 文件包含用于定义技能名称和说明的 frontmatter、功能概述以及调用技能的时机指导。文件夹中还可以包含脚本和其他资源子文件夹，供调用技能时使用。

> [!NOTE]
> 技能不一定需要包含其他文件和文件夹。Tailspin Toys 的 `quality-checks` 技能仅包含 `SKILL.md`，因为它会使用项目中已有的命令。

技能可以放在项目的 `.github/skills` 文件夹中，作为存储库资源供团队共享和重复使用；也可以放在用户技能文件夹 `~/.copilot/skills` 中。

## 查看技能

我们来看看 Tailspin Toys 团队创建的 `quality-checks` 技能，它用于运行单元测试、lint 和类型检查。

1. 返回 Codespace。在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读顶部的 `name` 和 `description`。说明会帮助 Copilot 判断何时调用技能。
3. 阅读指令，了解它们如何引导 Copilot 完成测试和 lint 流程。
4. 注意技能目前尚未包含 **Results output formatting** 部分。

## 修改前先运行技能

技能可以通过 Copilot CLI 直接调用，也可以使用自然语言调用。现在让 Copilot 运行技能中的三项检查。

1. 返回筛选功能对话，并切换到 Interactive 模式。
2. 使用以下提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 留意最后生成的报告。

## 自定义报告

我们希望得到一份更好的报告，说明运行了哪些操作、是否成功，以及工具实际返回了什么。现在更新技能，让它生成这样的报告。

1. 重新打开 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下部分：

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. 文件会自动保存。

## 运行更新后的技能

更改已完成，现在试用一下！Copilot CLI 可以在不重启对话的情况下重新加载已编辑的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前完全相同的提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 留意最后生成的报告，并与第一次的报告进行比较。

## 总结和下一步

你自定义并使用了现有智能体技能。本课中你：

- 查看了用于运行单元测试、lint 和类型检查的 `quality-checks` 技能；
- 自定义了结果报告格式；
- 重新加载并运行了技能。

此更改会与筛选功能一起提交到功能 PR。接下来，通过 [Playwright MCP 服务器][next-lesson]让 Copilot 直接与网站交互。

## 更多技能示例

以下社区示例仅供参考，不属于本课任务：

- [Agent Skills 规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表和打包导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
