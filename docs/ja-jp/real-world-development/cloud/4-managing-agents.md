---
title: "演習 4 - Agent を監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザー エクスペリエンスの改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。Cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

Copilot cloud agent に割り当てたタスクは、GitHub.com の [agents ページ][agents-page]など、さまざまな方法で管理できます。この Mission control では、オープンなプル リクエスト (PR) があるすべての agent のタスクを確認できます。実行中のセッションの操作内容を調べ、追加の指示を与えて作業を調整することもできます。

このレッスンでは、次のことを行います。

- agents ページを確認し、cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

ハイコントラスト モードを作成するよう agent に割り当てた後、チームはライト モードも追加するとよいと考えました。サイトのスタイル更新と切り替え機能を追加しているので、関連機能として含めるのが妥当です。ハイコントラストだけでなくライト モードも追加するよう、agent の作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインにあるタスクの一覧を確認します。割り当てたタスクが表示されます。たとえば次のようなタスクです。
   - コードベースのドキュメントを更新する
   - ゲームを変更する API を生成する
   - Web サイトにハイコントラスト モードを追加する
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。次のような操作が表示されます。
   - リポジトリからコードをチェックアウトする
   - Copilot 用の環境を作成する
   - MCP サーバーをセットアップする
   - タスクを完了するためにさまざまな手順を実行する

> [!NOTE]
> 表示される具体的な手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプル リクエスト (PR) ペインも確認します。監視しながら PR と変更されたファイルを見ることができます。

## Cloud agent の作業を調整する

実行中のタスクを確認したので、ハイコントラスト モードを作成中の Copilot に、ライト モードの toggle も追加するよう依頼します。

1. ハイコントラスト モードの追加に関するセッションを選択します。Copilot が付けたタイトルや現在の作業状況によって、表示される名前は異なります。

   ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot が作業中の agent タスクに指示を追加するダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業に追加する様子を確認します。

## Copilot の作業を続ける

更新されたタスクの作業を Copilot が開始します。メッセージを送信した時点で取り組んでいた手順が完了すると、新しい依頼が作業に組み込まれます。

この作業にも数分かかります。その間に、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot agents ページを確認しました。ここは Copilot cloud agent のタスクを監視・ガイドするための中心的な場所です。実行中と完了済みのタスクを追跡し、作業内容をレビューし、進行中のタスクを調整できます。

この演習では、次のことを行いました。

- Mission control と agents ページを確認し、cloud agent のタスクを監視しました。
- 実行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成したプル リクエストを[反復して改善し][next-lesson]ましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
