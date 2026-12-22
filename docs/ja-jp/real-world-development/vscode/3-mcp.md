---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agent →][next-lesson]

Agent mode でフィルタリング機能を作成しました。プル リクエストを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに **Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作して機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- ブラウザーでフィルタリング機能を手動テストするよう Copilot に依頼します。
- ブランチを公開し、フィルタリングの PR を作成します。

## Model Context Protocol (MCP) とは

Agent mode は、エディターの外にあるツールを使えると、さらに強力になります。Model Context Protocol (MCP) を使うと、Copilot は外部のツールやサービスに接続できます。MCP は、エージェントがツールやサービスと通信するための標準です。

![agent mode の内部と、コンテキスト、LLM、ツール（MCP サーバーや VS Code 拡張機能が提供するツールを含む）とのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)を使うと、AI エージェントが外部ツールやサービスと通信できます。MCP を利用することで、リソースから最新情報にアクセスしたり、ツールを使ってユーザーに代わる操作を実行したりできます。

ツールとリソースには MCP サーバーを介してアクセスします。MCP サーバーは AI エージェントと外部ツールやサービスの橋渡しを行います。既存の API や NPM パッケージなどのローカル ツールとの通信も管理します。MCP サーバーごとに、エージェントが利用できるツールとリソースが異なります。

よく使われる MCP サーバーには、次のようなものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を利用できます。リポジトリの作成や更新、Issue とプル リクエストの管理などをエージェントが実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を利用できます。Web ページへの移動、フォームの入力、ボタンの選択などをエージェントが実行できます。

ほかにも、さまざまなツールやリソースを利用できる MCP サーバーがあります。GitHub では、見つけやすさとエコシステムへの貢献を促進するために[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティに関しては、MCP サーバーもほかの依存関係と同じように扱ってください。利用する前にソース コードを注意深く確認し、公開元を確かめ、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使用し、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

このプロジェクト テンプレートには `github` が含まれているため、前の演習で Copilot がバックログの Issue を読み取れました。これは[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code は HTTP で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと Copilot が操作可能なブラウザーを利用できます。今回の機能をテストするのに適しています。

1. `.vscode/mcp.json` で、`github` と並べて `playwright` エントリを追加し、ファイルを次のようにします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` は**ローカル** サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグを付けると、Playwright は画面を表示せずにブラウザーを実行します。デスクトップ画面がない Codespace で実行するために必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンド テストにすでに Playwright を使っているため、必要なブラウザーも通常はインストールされています。Copilot がブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行するよう依頼して、もう一度試します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要になったときに**起動します。Copilot が初めてサーバーのツールを使うときに、VS Code はサーバーを起動して、信頼するかどうかを確認します。

1. `.vscode/mcp.json` で `playwright` エントリの上に **Start** が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認されたら、構成をレビューして信頼する操作を選択し、起動を許可します。

手動での起動は任意です。スキップしても、次の手順で Copilot が初めてツールを使うときに、VS Code がサーバーを起動して信頼するか確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作する実際のブラウザーを提供します。自分でアプリを操作して確認する代わりに、エージェントにページを開き、移動してフィルターを適用し、結果を読み取って報告してもらえます。会話から離れず、機能が期待どおりに動くことを確認できます。

Playwright MCP サーバーは、スクリーンショットではなくページの[アクセシビリティ ツリー][playwright-mcp-server]を使って動作します。エージェントは支援技術と同じように、ボタン、リンク、リスト項目など、ラベルが付いた構造化要素を調べます。そのため、簡単な機能確認をアクセシビリティの簡易チェックとしても活用できます。

サーバーを接続してアプリを起動した状態で、作成したフィルタリング機能を試すよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ基準と照らし合わせて要約を確認します。問題がある場合は、プル リクエストを作成する前に質問したり、コードを修正するよう依頼したりします。

> [!NOTE]
> テストするには、アプリが `http://localhost:4321` で起動している必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。Copilot が Playwright MCP サーバーを初めて使うときに、ブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからないと報告された場合は、`npx playwright install chromium` を実行するよう依頼して、もう一度試します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能が動作することを確認できたので、チームがレビューできるようプル リクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace で **Source Control** パネルに移動し、Copilot が変更したファイルを確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを使って commit メッセージを生成します。

   ![Copilot が変更したファイルを示す Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してリポジトリにブランチを push します。

## プル リクエストを作成する

github.com や GitHub コマンドライン インターフェイス (CLI) など、PR の作成方法はいくつかあります。GitHub Copilot を使っているので、関連する Issue を探し、紐付けた PR を作成するよう Copilot に依頼しましょう。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. agent ドロップダウンで **Agent** が選択されていることを確認し、Copilot が GitHub ツールを使えるようにします。
3. 次のように Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を集めて操作を実行する際に求められたら、**Continue** を選択します。GitHub ツールを初めて使うときに GitHub 認証を求められた場合は、画面の指示に従います。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択し、プル リクエストをレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリングのプル リクエストを作成しました。

MCP サーバーで機能を*テスト*しましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティ レビューのような作業に役立つ[custom agent][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
