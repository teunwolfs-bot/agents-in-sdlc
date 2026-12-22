---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、参考リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローに取り組みました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを調べ、フィルタリングの Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- フィルタリングの Issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- custom instruction でエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリング機能を試しました。
- 品質保証 (QA) custom agent を作成して選択し、要件、カバレッジ、skill の結果、ブラウザーで確認した根拠を評価しました。
- フィルタリングの変更全体をレビューし、その PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使うスラッシュ コマンドを確認しました。

## リリースした機能

このワークショップには、更新済みの `main` から作成した別々のブランチで進める PR の節目が 2 つあります。

1. **星評価:** 既存の `starRating` と評価がない場合の状態をゲーム カードに表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して関連するテストを追加します。

フィルタリングを計画してから PR を開くまで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、この作業は 1 つの PR にまとめています。

## さまざまな方法による検証

自動テスト、自分で行うブラウザー確認、MCP を使った Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` skill は、単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA agent は PR の前に、それらの結果と要件およびテスト カバレッジをまとめてレビューしました。

追加するテストは、実際の不足を補うものにします。新しいテストが不要な QA の実行も適切な場合があります。マージを許可する前にコードと根拠をレビューし、変更後は影響を受ける根拠を更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールは、生成する内容に影響します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。こうしたカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。instruction は標準を定め、skill は繰り返し行う作業を説明し、custom agent は専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、変更とツールの実行結果も確認してください。

タスクに合わせて**モードとモデル**を選びます。実装前に方針を考えるには **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、明確に範囲を定めた作業には **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同様に、コンテキストも重要です。何を、なぜ、どのように作りたいのかを明確に伝えると、生成結果が大きく変わります。

## さらに試す

コアとなるワークフローを学びました。Copilot CLI には、ほかにも次のような機能があります。

- `/review` を使い、code review agent に変更の分析を依頼します。
- `/rubber-duck` を使い、問題について話し合って別の視点を得ます。
- `/fleet` を使い、独立したサブタスクを並行して進めます。
- `/worktree` を使い、別のタスクを分離します。
- `/delegate` を使い、Copilot cloud agent にタスクを送ります。

## 次のステップ

ツールを上達させるには、使い続けることが一番です。本番コード、趣味のコード、何年も作りたいと思っていた小さなアプリなどで活用してください。学んだことをチームと共有し、チームのメンバーからも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys をさらに拡張するには、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
