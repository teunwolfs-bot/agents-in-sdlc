---
title: "课程 8 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、指令更新、技能更新、质量保证（QA）配置文件和测试都保存在同一分支上。现在将它们放在一起审查并创建拉取请求。之前你手动合并了星级评分拉取请求（PR）；这次将让 **Agent Merge** 管理合并流程。

> [!NOTE]
> 通常会把功能、指令更新、技能更新和 QA 智能体拆分到几个独立 PR 中。为了简化工作坊流程，筛选和质量工作流都保留在同一个对话和分支中，最终一并提交到此 PR。

在本课中，你将：

- 了解 Agent Merge 及其如何自动化合并流程；
- 检查完整的功能更改和验证证据；
- 创建筛选功能 PR；
- 完成审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，你使用 Copilot 规划、实现并验证了一项功能。现在，Tailspin Toys 希望自动化处理剩余的 PR 工作，同时由开发人员掌控合并授权。

## 认识 Agent Merge

**Agent Merge** 会自动完成合并拉取请求前的剩余工作。启用后，Copilot 会处理阻碍 PR 合并的事项，例如修复失败的持续集成（CI）检查、回复审查评论，以及在需要时变基；随后，在存储库允许的情况下启用 GitHub 自动合并。

到目前为止，都是你自己选择 **Merge pull request**。Agent Merge 可以接手这项工作。启用 Agent Merge 前，请先审查更改并确认已准备好合并。

## 使用 Agent Merge 管理 PR

代码已完成，现在一起审查、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用 `/pr create` 创建 PR。
5. 使用 `/pr agentmerge` 激活 Agent Merge。
6. Copilot 会监控 PR 的持续集成流程。所有检查成功后，它会执行合并。
7. 确认 Copilot 显示了类似“PR #14 was squash-merged successfully.”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需的批准、分支保护、合并队列、存储库设置或权限限制。如果操作受阻，请查看报告的原因，并在存储库允许的情况下手动完成审查后的合并。

## 总结和下一步

你自动化了开发流程中的多个环节，包括生成代码、测试和验证代码，以及处理拉取请求。本课中你：

- 了解了 Agent Merge 及其如何自动化合并流程；
- 检查了完整的功能更改和验证证据；
- 创建了筛选功能 PR；
- 完成审查后启用 Agent Merge，并确认 PR 已合并。

接下来，[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，管理上下文、模型和共享，并了解可选的云委派功能。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
