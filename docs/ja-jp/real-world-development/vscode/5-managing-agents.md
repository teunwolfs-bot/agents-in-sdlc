---
title: "演習 5 - Agent を監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agent][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、コードベースを調べ、変更を提案し、ファイルを編集してコマンドを実行するなど、自律的に作業します。VS Code の Copilot Chat では、ツールの呼び出しやファイル編集をリアルタイムで確認できます。差分をインラインでレビューし、変更ごとに承諾または取り消しを選び、エディターから離れずに追加のプロンプトで会話を調整できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視します。
- 提案されたファイルの編集をレビューして承諾します。
- セッションの途中で agent に追加の指示を出し、ハイコントラスト モードと並行してライト モードを追加します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ custom agent は、ハイコントラスト モードを実装しています。作業中にデザイン チームから追加の依頼がありました。既定のテーマが暗すぎると感じるユーザー向けに、ライト モードも切り替えられるようにしたいとのことです。最初から新しい会話を始めるのではなく、既存のセッションに指示を追加して作業を拡張します。

## Copilot の進捗を監視する

Copilot Chat ビューでは、agent が調査したファイル、実行したコマンド、提案した編集など、各ステップを確認できます。ファイルの編集は差分と **Keep** / **Undo** コントロールとともにチャット内に表示されます。

1. 演習 4 で使用した Copilot Chat ビューに戻ります。
2. agent の作業中にチャットをスクロールし、ツール呼び出しを確認します。ファイルの読み取りや編集、実行を求められるターミナル コマンドが表示されます。
3. agent がファイルの編集を提案すると、差分がインラインで表示されます。
   - **Keep** を選択すると変更を承諾します。
   - **Undo** を選択すると変更を取り消し、agent に再度対応を依頼します。
4. チャット上部の **Files changed** を開くと、このセッションで agent が変更したファイル全体を確認できます。

> [!NOTE]
> ターミナル コマンドの実行などで許可が必要な場合、agent は一時停止して **Allow** の確認を表示します。内容を確認し、実行を許可するコマンドだけ承認してください。

5. agent がハイコントラスト モードを実装し終えるまで待ちます。完了すると、変更内容をまとめたメッセージが表示されます。

## Agent にライト モードを追加してもらう

ハイコントラスト モードができたら、同じ会話でライト モードの切り替え機能を追加します。前の作業と同じチャット セッションを使うため、agent は編集したコンポーネント、スタイルの方法、設定を local storage に保存する方法などのコンテキストを保ったまま作業します。

1. Copilot Chat の入力欄に、次のフォローアップ プロンプトを送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. agent はすでに行った変更を調べ、ライト モードの追加を提案します。
3. ハイコントラスト モードのときと同様に、新しい編集を確認します。各差分で **Keep** または **Undo** を選択します。
4. agent が意図と異なる方向に進んだ場合（例: 好みと異なる方法で toggle UI をリファクタリングしようとする場合）は、チャット入力欄の横にある **Stop** ボタンで作業を中止し、具体的な追加指示を送ります。

> [!TIP]
> 進行中のセッションに指示を追加すると、最初からやり直すより短時間で調整できます。フォローアップ プロンプトで、変更（「CSS を簡潔にするため、selector を重複させず CSS 変数を使ってください」）、修正（「3 つ目の toggle は追加せず、既存の設定パネルにライト モードを統合してください」）、範囲の拡張（「両方の toggle にキーボード ショートカットも追加してください」）を依頼できます。

## 変更されたファイルをレビューする

commit する前に、agent が変更したすべてのファイルを確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更されたファイルの一覧全体を確認します。Astro コンポーネント、スタイル、関連するテストが更新されているはずです。
3. 変更されたファイルをいくつか開き、差分を確認します。custom agent が指定したアクセシビリティの手法（ARIA 属性、キーボード操作、セマンティック HTML、local storage による設定の保持）が反映されていることを確認します。
4. 問題がなければ、Source Control パネルで変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat の agent mode で進行中のセッションを監視して調整しました。ファイルの編集をレビューして承諾または取り消しを選び、コンテキストを失わずにフォローアップ プロンプトで作業を拡張しました。

このレッスンでは、次のことを行いました。

- agent の作業をリアルタイムで監視しました。
- 個々のファイル編集を承諾または取り消しました。
- フォローアップ プロンプトを使い、セッションの途中で指示を追加しました。

[次のレッスン][next-lesson]では、アクセシビリティ対応の変更をプル リクエストとして公開し、このラボで local custom agent が作成した変更を確認します。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode を使う][agent-mode]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
