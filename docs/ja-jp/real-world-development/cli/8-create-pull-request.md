---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instruction、skill の更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) プロファイル、テストは、1 つのブランチに保存されています。全体をレビューして、プル リクエストを作成しましょう。最初の星評価のプル リクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にマージ処理を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA agent をいくつかの PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質ワークフロー全体を 1 つの会話とブランチで進め、この PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を確認します。
- 機能全体の変更と検証の根拠を調べます。
- フィルタリングの PR を作成します。
- レビュー後に限って Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルタリング機能の作業を通じて、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys では、マージの許可を開発者が管理しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プル リクエストを取り込むまでに必要な残りの作業を自動化します。有効にすると、Copilot は PR の阻害要因（失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じた rebase など）に対処します。その後、リポジトリで許可されていれば GitHub の auto-merge を有効にします。

ここまでは、自分で **Merge pull request** を選択しました。Agent Merge にその役割を任せることもできます。有効にする前に作業をレビューし、マージできることを確認してください。

## Agent Merge で PR を管理する

コードがそろったので、全体をレビューして PR を作成し、残りの処理を Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力して agent ダイアログを開きます。
3. 選択肢から **Default** を選んで <kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功すると、マージが実行されます。
7. 「PR #14 was squash-merged successfully.」のようなメッセージが Copilot から届いたことを確認します。

> [!IMPORTANT]
> Agent Merge は必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限不足を回避しません。処理が止まった場合は、報告された理由を確認し、リポジトリで許可されている方法でレビュー済みのマージを手動で完了します。

## まとめと次のステップ

コードの生成、テストと検証、プル リクエストの処理など、開発プロセスのいくつかの段階を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を確認しました。
- 機能全体の変更と検証の根拠を調べました。
- フィルタリングの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、任意のクラウドへの委任に役立つ Copilot CLI のスラッシュ コマンドを確認します。[次のレッスン][next-lesson]に進みましょう。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
