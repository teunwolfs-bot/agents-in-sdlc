---
title: "演習 3 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルで agent を定義し、対象を絞った instruction、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に提供します。チームの専門知識を再利用可能な agent にできます。たとえば、[WCAG][wcag]への準拠を確認するアクセシビリティ agent、安全なコーディング プラクティスに従うセキュリティ agent、一貫したテスト パターンを維持するテスト agent などです。

Custom agent は、プロジェクトの `.github/agents` フォルダー内の Markdown ファイル、またはグローバルな `~/.copilot/agents` に定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、agent の動作、専門知識、instruction を定義する Markdown のプロンプトを記述します。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept]には、役割の重なりがあります。どちらも主に Markdown ファイルで定義し、AI に処理方法を伝えます。簡単に区別すると、**custom agent は作業者、skill はツール**です。

Custom agent は独自のコンテキスト ウィンドウを持ち、作業の一環として skill（さらには別の agent）を調整します。このラボでは、アクセシビリティ custom agent がガイドラインに照らしてサイトをレビューし、変更します。その際にプル リクエスト ワークフローの skill や、テストを実行・管理する skill を呼び出すことがあります。

> [!NOTE]
> Custom agent の作成方法に唯一の正解はありません。AI を使うほかの場面と同様、環境やシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、次のことを行います。

- custom agent の定義方法を確認します。
- custom agent にタスクを割り当てます。

## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるよう取り組んでいます。最近、一部のユーザーから、テキストと背景のコントラストが十分でないため、現在のダーク テーマが読みにくいという意見が寄せられました。このアクセシビリティの課題に対応するため、デザイン チームはユーザーが切り替えられるハイコントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ早く実装します。custom agent を使って機能を生成しましょう。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのようにガイドするか確認しましょう。

Codespace に戻り、アクセシビリティ custom agent ファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読んで、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成するときの主な責任
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある問題と間違い

## Issue を作成して割り当てる

Mission control は、環境内のすべての agent を管理する場所です。Copilot cloud agent にタスクを割り当て、進行状況を確認し、必要に応じて追加のガイダンスを与えられます。まず、ハイコントラスト モードの実装を Copilot に依頼します。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択し、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択し、空のテンプレートで Issue を作成します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. 一覧から **Accessibility agent** を選択します。

   ![custom agent の割り当て画面で、Accessibility agent が選択されている](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを開始します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた AI アシスタントである、GitHub Copilot の [custom agent][custom-agents]を確認しました。Custom agent を使うと、チームの専門知識や標準を再利用できる形にまとめ、Copilot が効率よく作業できるようにガイドできます。

この演習では、次のことを行いました。

- custom agent の定義方法を確認しました。
- custom agent にタスクを割り当てました。

Copilot がハイコントラスト モードを実装している間に、次は Mission control から[agent セッションを監視して調整し][next-lesson]ましょう。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使う準備][org-custom-agents]
- [Enterprise で custom agent を使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: Agent を監視・管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
