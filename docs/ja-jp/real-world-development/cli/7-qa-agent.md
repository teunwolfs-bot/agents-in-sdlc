---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

これまで `quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザー上のフィルタリング機能を確認しました。次はこれらの機能を、明確な QA プロセスを定義した custom agent にまとめます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP ツールと連携する仕組みを確認します。
- 再利用できる品質保証プロファイルを作成して確認します。
- QA agent を選択し、フィルタリングの Issue と照らして調査結果をレビューします。

## シナリオ

Tailspin Toys では、プル リクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー上の動作を一貫してレビューしたいと考えています。custom agent を使うと QA プロセスをまとめ、再利用できるレポートを作成できます。

## Custom agent とは

custom agent は、Markdown プロファイルで定義する専門特化型の Copilot です。プロファイルには、エージェントの目的、instruction、利用可能なツールを記述します。このワークショップでは `.github/agents/qa.agent.md` で QA の役割を定義し、Copilot CLI で選択します。

これまで使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を説明し、`quality-checks` skill は繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、要件を評価して結果を報告するために、Copilot がこれらの機能をどう使うかを指定します。これらを置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用できる QA プロファイルの作成を Copilot に依頼します。プロファイルでは、実行するチェックと守るべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、新しい custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しい agent を使う前に、Copilot が意図した QA の流れと制限を反映したことを確認します。これにより、検証だけを依頼したのに不完全または範囲の広すぎる agent が機能を変更するのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は省略可能ですが、指定すると agent の表示名が分かりやすくなります。
3. プロファイルの instruction を読み、QA が要件から確認を始め、リポジトリの instruction に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示して報告し、実装コードを変更する前に確認を求め、変更を commit したりプル リクエストを開いたりしないことを確認します。
5. これらの責任や制限が欠けている場合は、続ける前に既定のエージェントに修正を依頼します。

## Issue を基に QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。プロファイルを作成したあと同じフィルタリングの会話を再開し、QA を選択して、Issue と計画の決定事項を使えるようにします。

1. 次のプロンプトを使って agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> agent を作成した直後は、利用可能な agent の一覧に表示されない場合があります。agent は存在しているので、上記のコマンドで有効にできます。

2. 次のプロンプトを使って、QA agent に機能をレビューするよう依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 作業が終わったら、レポートを確認します。

## まとめと次のステップ

再利用できる専門家の役割をワークフローに追加し、その作業をレビューしました。このレッスンでは、次のことを行いました。

- custom agent が instruction、skill、MCP ツールと連携する仕組みを確認しました。
- 再利用できる品質保証プロファイルを作成して確認しました。
- QA agent を選択し、フィルタリングの Issue と照らして調査結果をレビューしました。

実装、skill の更新、QA プロファイル、テスト、検証レポートの準備ができました。次は、変更を機能 PR にまとめて Agent Merge を使います。[次のレッスン][next-lesson]に進みましょう。

## リソース

- [Copilot CLI 用の custom agent を作成する][create-agents]
- [Custom agent の構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
