---
title: "演習 4 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルで agent を定義し、対象を絞った instruction、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に提供します。チームの専門知識を再利用可能な agent にできます。たとえば、[WCAG][wcag]への準拠を確認するアクセシビリティ agent、安全なコーディング プラクティスに従うセキュリティ agent、一貫したテスト パターンを維持するテスト agent などです。

Custom agent は、プロジェクトの `.github/agents` フォルダー内の Markdown ファイル、またはグローバルな `~/.copilot/agents` に定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、agent の動作、専門知識、instruction を定義する Markdown のプロンプトを記述します。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept]には、役割の重なりがあります。どちらも主に Markdown ファイルで定義し、AI に処理方法を伝えます。簡単に区別すると、**custom agent は作業者、skill はツール**です。

Custom agent は独自のコンテキスト ウィンドウを持ち、作業の一環として skill（さらには別の agent）を調整します。この演習では、アクセシビリティ custom agent がガイドラインに照らしてサイトをレビューし、変更します。その際にプル リクエスト ワークフローの skill や、テストを実行・管理する skill を呼び出すことがあります。

> [!NOTE]
> Custom agent の作成方法に唯一の正解はありません。AI を使うほかの場面と同様、環境やシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるよう取り組んでいます。最近、一部のユーザーから、テキストと背景のコントラストが十分でないため、現在のダーク テーマが読みにくいという意見が寄せられました。このアクセシビリティの課題に対応するため、デザイン チームはユーザーが切り替えられるハイコントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ早く実装します。custom agent を使って機能を生成しましょう。

この演習では、次のことを行います。

- 既存のアクセシビリティ custom agent を確認します。
- Copilot Chat でアクセシビリティ agent を使い、ハイコントラスト モードを実装します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのようにガイドするか確認しましょう。

Codespace に戻り、ターミナルを開いて `main` から新しいブランチを作成し、アクセシビリティの作業を開始します（演習 3 のフィルタリング PR とは分けて作業します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読んで、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成するときの主な責任
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある問題と間違い

## Copilot Chat で custom agent を使う

VS Code の Copilot Chat ビュー下部にある agent ドロップダウンには、`.github/agents` で定義されたすべての custom agent が表示されます。Custom agent を選択すると、その agent の instruction とツールを使う会話になります。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。重要な箇所では手順内で説明します。

1. Chat ビューの agent ドロップダウンで **Agent** が選択されていない場合は、選択します。

   ![Chat ビューの agent picker の画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビューの下部にある agent ドロップダウンを選択します。現在の agent が表示されます。既定では **default** です。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ agent に送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案して、プロジェクト ファイルに適用します。各編集はファイル パスと差分とともにチャットに表示されます。
6. 変更されたファイルの一覧が更新され、agent が編集したファイルを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加え、作業中に Astro コンポーネント、CSS、関連するテストなどの既存ファイルを編集します。

次の演習では、進行中の作業をレビューして調整します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた AI アシスタントである、GitHub Copilot の [custom agent][custom-agents]を確認しました。Custom agent を使うと、チームの専門知識と標準を再利用できる形にまとめ、Copilot が効率よく作業できるようにガイドできます。

この演習では、次のことを行いました。

- custom agent の定義方法を確認しました。
- Copilot Chat の agent mode で custom agent を使いました。

次は[agent の作業を監視して調整し][next-lesson]、変更を確認しながら同じセッションにライト モードの切り替え機能を追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の構成][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: Agent を監視・管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
