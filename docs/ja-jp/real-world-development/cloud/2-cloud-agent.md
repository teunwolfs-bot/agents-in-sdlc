---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instruction][previous-lesson] |
|:--|

技術的負債の課題を抱えていない組織は、ほとんどありません。未解決のセキュリティ課題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能追加などのタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、時間のかかる作業を委任し、開発を加速させ、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コード生成用の環境をカスタマイズする
- 安全に操作を実行する
- Issue の範囲を明確にすることの重要性を学ぶ
- Issue を Copilot に割り当てる

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを作成した開発業者は、ドキュメントを適切に整備していませんでした。実際にはドキュメントがほとんどありません。まず、アプリケーション内のすべての export 関数に TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリのほかのタイトルなど、関連ゲームを表示して、閲覧を続けられるようにします。洗練された実装はまだ必要なく、ユーザー エクスペリエンス (UX) の受け入れテストに使える程度で十分です。現時点では優先度の高い Issue がほかにもあるため、この作業は後回しになっています。

いずれも優先度が下がりやすいタスクの例で、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent が非同期に作業している間、開発者はほかのタスクに集中できます。その後、Copilot の作業をレビューして、すべてが想定どおりであることを確認できます。

## GitHub Copilot cloud agent とは

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、さまざまな方法で作業を依頼できます。割り当て後、Copilot は進行状況を追跡するドラフト プル リクエストを作成し、環境を準備して、タスクに取り組みます。作業中または完了後に Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プル リクエストで通知されます。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法のような機能はありません。考える手間を省けるわけではありません。一見簡単そうな作業でも、詳しく調べると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲を明確にする][cloud-agent-best-practices]ことが大切です。AI ペア プログラマーのように扱い、段階的に作業して学び、試し、状況に合わせて調整してください。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instruction

前の演習では、custom instruction と Copilot をガイドする仕組みを学びました。すでに custom instruction のハンズオンを完了していれば、`.github/copilot-instructions.md` の効果を確認しています。まだの場合は、今のうちに確認しましょう。Copilot cloud agent に作業を依頼する前に、このリポジトリに含まれている instruction file を読み取り専用で確認し、後からその影響を見つけられるようにします。

GitHub Web UI または、起動中の Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この instruction は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、作成されたプル リクエストで TSDoc doc comment、TypeScript の規約、コメント ヘッダーを確認します。これらは instruction file に基づいています。後の演習で PR をレビューするときにも説明します。

## Copilot cloud agent 用の開発環境をセットアップする

誰がコードを書く場合でも、通常は環境の準備とセットアップ スクリプトの実行が必要です。ソフトウェア エンジニアと同様に作業する Copilot にタスクを割り当てる場合も同じです。

Cloud agent は作業環境に [GitHub Actions][github-actions]を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係を利用できるように環境をカスタマイズできます。ラボの流れを円滑にし、学習機会を提供するため、このワークフローは事前に設定されています。単一の Astro app に必要な Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、マイグレーションと seed を適用済みの SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot は操作に独自の token を使います。ここでは手順に必要な最小限の権限を設定してください。
    permissions:
      # 依存関係のインストールなどのためにセットアップ手順でリポジトリを clone する場合は、`contents: read` 権限が必要です。clone しない場合は、手順の完了後に Copilot が自動的に実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js（app 全体は Astro と Drizzle/libSQL です）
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

      # ビルドとテスト用のデータを準備するため、ローカル SQLite データベースにマイグレーションと seed を適用します。
      - name: Set up the database
        run: npm run db:setup
```

このワークフローはほかの GitHub Actions ワークフローと似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` というジョブが 1 つあります。このジョブは、Copilot がプル リクエストの作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに、ワークフローの動作をテストできます。

## コードにドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトでは情報が古かったり、ドキュメント自体がなかったりします。こうした技術的負債は放置されがちで、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成が得意なので、cloud agent に割り当てるのに適した Issue です。Copilot はバックグラウンドでドキュメントを作成します。後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して新しい Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て内容](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 作成されたプル リクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。新しい PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認できます。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot はセットアップ ワークフローを実行して環境を作成し、プロジェクトを分析して、問題に取り組む方法を検討しています。

13. リストと、Copilot が実行するタスクを確認します。
14. プル リクエストのタイムラインを下へスクロールし、Copilot が Issue の作業を始めたという更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するために、ブラウザーを更新する必要がある場合があります。

16. ライブ セッションをスクロールし、Copilot がどのように問題に取り組んでいるかを確認します。コードベースの調査、現在の状態の把握、計画を考えて決定するための一時停止、コードの作成などを行います。

作業には数分かかる場合があります。Copilot cloud agent の主な目的は、タスクを非同期に実行して、私たちがほかの作業に集中できるようにすることです。この機能を活用して、別のタスクも Copilot cloud agent に割り当ててから、アプリケーションに機能を追加する作業に取り組みましょう。

## ゲーム詳細ページに関連ゲームのセクションを追加する

前述のとおり、GitHub Copilot cloud agent の大きな利点の 1 つは、作業を分担できることです。自分がある作業を進めている間に、agent が別の作業を進められます。デザイン チーム向けの関連ゲーム機能は時間がかからないとしても、その間に別の作業を進められます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

すぐに Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![目の絵文字で Issue の作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、常に監視する必要はありません。完了してからレビューします。ここからは custom agent の作成と使用に進みましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents]を確認しました。Cloud agent に Issue を割り当て、非同期に作業させることができます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに活用できます。

この演習では、次のことを行いました。

- コード生成用の環境をカスタマイズしました。
- 安全に操作を実行する方法を確認しました。
- Issue の範囲を明確に定めることの重要性を学びました。
- Issue を Copilot に割り当てました。

Cloud agent がバックグラウンドで作業している間に、custom agent の作成と使用に進みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認した custom instruction も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
