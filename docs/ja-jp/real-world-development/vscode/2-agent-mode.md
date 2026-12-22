---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションに簡単な変更を加えるだけでも、通常は複数のファイルを更新し、テストを実行する必要があります。開発者は通常、必要なファイルを探し、変更を加え、テストを実行し、問題をデバッグし、見落としたファイルを見つけ、さらに更新します。作業は次々に続きます。

こうした作業に役立つのが Copilot Agent Mode です。

Copilot Agent Mode は、IDE 内でより自律的に動作します。開発者と同じように、まず既存のプロジェクト構造を調べ、必要な更新を行い、テストなどのタスクを実行して、見つかった間違いを自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加する方法を見ていきましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途に設計されています。Agent mode は IDE 内で作業し、短いフィードバック サイクルで対話しながら進めます。Cloud agent はチームの開発者のように非同期で作業し、Issue とプル リクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを見つけて、複数のファイルを連携して変更する方法
- GitHub Copilot Agent Mode で UI とデータ レイヤーをまたぐ新機能を実装する方法
- Copilot Agent Mode が生成した変更とテストをレビューしてからコードベースにマージする方法

## シナリオ

ゲームの一覧が増えてきたので、カテゴリや発行元で絞り込めるようにします。前の演習で publishers helper を追加しました。今回は、Copilot Agent Mode を使って残りのデータ レイヤー、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を始める前に、Tailspin Toys の Web サイトを見て、現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro app で、ビルド時にページを静的 HTML としてレンダリングします。各ページは frontmatter から Drizzle ORM を使ってローカル SQLite データベースに直接クエリを実行します。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス helper は `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う、小規模でスコープを限定した Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるよう、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習を終えた後は `main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace で新しいターミナル ウィンドウを開きます。
3. `main` を更新してから、フィルタリング用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL を含むメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くように求めるダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL のリンクを選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。Codespace が Web サーバーをホストするための、プライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、その機能を確認します。主な機能は次のとおりです。

- **ホーム ページ**: ボードゲームの一覧とタイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、そのタイトル、説明、発行元、カテゴリなど、詳細情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。重要な箇所では手順内で説明します。

Web サイトはすでに動作しますが、機能を追加して改善したいと考えています。まずバックログを確認します。テンプレートからプロジェクトをセットアップすると、Issue のバックログが自動的に作成されています。GitHub Copilot に項目を表示してもらいましょう。

1. Chat ビューの agent ドロップダウンから **Agent** を選択します。**Agent** agent は、自律的に計画を立て、複数のファイルを変更し、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューの agent picker の画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使ったため、指示に記載しています。提案に一貫性を持たせてスムーズに学習できるようにしていますが、LLM は確率的に動作するため、ワークショップの記載と異なる提案が生成されることがあります。これは想定どおりです。

> [!NOTE]
> LLM の性質上、Copilot は別の MCP コマンドを使うことがありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信し、Issue のバックログについて質問します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択し、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が、ユーザーにとって有用と考える順に項目を並べてくれたことを確認します。

## Instruction file を確認する

Copilot にコードを生成してもらう前に、作業のコンテキストとして使う instruction file を確認します。Web サイトに機能を追加するときの方法を説明する [user interface (UI)][ui-instructions] instruction file を利用します。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の全般的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト容易性、アクセシビリティに関する原則
   - Astro、Tailwind CSS、Drizzle など、各ファイル種別に関する instruction へのリンク

> [!TIP]
> Instruction file から、別の instruction file やプロジェクト内のファイルを参照できます。パスは instruction file からの相対パスです。これにより再利用が可能になり、複雑な指示を小さく管理しやすい単位に分け、参考にできる例やテンプレートを提示できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルタリング機能を実装する

フィルタリングを完了するには、少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) に残りのフィルタリング ロジックを追加または調整する
- フィルタリングの動作を対象とするテストを追加または更新する
- ゲーム一覧ページにフィルタリング UI を追加する

さらに、コードベースにマージする前にテストを実行して成功させる必要があります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、instruction file を追加します。

   ![UI instruction file を選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker の画面](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. 次のプロンプトで、バックログの関連 Issue に基づく機能の実装を Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを探す様子を確認します。データ レイヤーの helper、UI、テストが見つかり、ファイルの変更とテストの実行が始まります。

   ![Copilot がプロジェクトのファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調べ、ファイルを変更し、テストを実行します。タスクとコードベースの複雑さによっては、数分かかる場合があります。作業中、エディターに **Keep** と **Undo** のボタンが表示されることがあります。完了時に変更ごとの **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテストの実行を確認するダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot は、タスクを完了してエラーがなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode とのセッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新しい機能を確認します。
11. すべてが動作し、コードのレビューも完了したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot Agent Mode で Tailspin Toys の Web サイトに機能を追加する方法を確認しました。

- GitHub Copilot Agent Mode で UI とデータ レイヤーをまたぐ機能を実装できます。
- Copilot Agent Mode はプロジェクトを調べ、関連ファイルを見つけて、複数のファイルを連携して変更できます。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューできます。

次は、[Playwright MCP サーバー][next-lesson]で機能をテストし、プル リクエストを作成します。

### 発展演習 - ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを実装してもらいましょう。プロンプトを作るときは、次の点を検討してください。

- 既存の instruction file を使うなど、ベスト プラクティスに従う。
- ページ サイズをユーザーが選べるようにするか、固定するかを決める。
- 希望どおりに実装できるよう、必要なガイダンスをプロンプトに含める。
- 必要に応じて変更を依頼し、コンテキストを追加して Copilot と反復する。Copilot を使った通常の開発フローです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
