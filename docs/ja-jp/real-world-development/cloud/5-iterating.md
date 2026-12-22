---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Agent を管理する][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加に関する複数のタスクで GitHub Copilot と作業してきました。コードにドキュメントを追加し、デザイン チームが改善を続けられる関連ゲーム機能を作成し、ハイコントラストとライト モードの toggle を含むアクセシビリティ機能を実装するよう依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、ほかのチーム メンバーがレビューできるようにする前に改善しましょう。

### シナリオ

これまで何度も説明したとおり、生成 AI を使ってもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。そこで、GitHub Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認してから、チームによるレビューを有効にしましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期かつ監督なしでタスクを実行するため、安全性を確保するためのセキュリティ上の制約があります。

- Copilot はリポジトリへの読み取りアクセス権を持ち、書き込みアクセスは作業用ブランチ**のみ**に限定されます。
- Cloud agent は GitHub Actions 内で動作し、そこで分離された一時的な環境を作成して作業します。
- GitHub Actions のワークフローを実行するには、人間による承認が必要です。
- MCP サーバーなど、[外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が作成した最初のプル リクエスト (PR)、コードへのドキュメント追加を確認します。GitHub.com の通常の PR インターフェイスを使います。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされているという警告が表示される場合があります。Copilot は外部 MCP サーバーへの接続を含む外部リソースへのアクセスが既定で制限されているため、これは**想定内**です。必要に応じて、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択し、プル リクエストの一覧を開きます。
3. **Add missing documentation** など、同様のタイトルが付いたプル リクエストを開きます。

> [!NOTE]
> Copilot がまだタスクに取り組んでいる場合、PR に **[WIP]** が表示されます。その場合は Copilot が作業を終えるまで待ちます。数分かかる場合があるので、休憩したり、ここまでに学んだ内容を振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選択して変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc の doc comment など、追加されたドキュメントを確認します。具体的な変更内容は実行ごとに異なります。

   変更を確認するときは、TSDoc の doc comment、TypeScript の規約、コメント ヘッダーを探します。これらは演習 2 の最初に確認した custom instruction file によるものです。

6. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
7. ワークフローの実行が承認待ちであることを示す表示を確認します。
8. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プル リクエストで Copilot と作業する方法は、一方通行ではありません。チーム メンバーに依頼するのと同じように、PR やコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、変更に対応する新しいセッションを開始します。結果は確率的に変わるため、依頼内容を厳密には指定しません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの概要を説明するコメント ヘッダーを追加する
- TypeScript と Astro のファイルに TSDoc doc comment を追加する
- Astro app の構造を説明する README を作成する

1. 生成されたドキュメントに変更を依頼するコメントを追加し、ほかのユーザーと同様に **@copilot** をメンションします。上記の例や、コードベースで追加したいドキュメントの変更を依頼してください。
2. **View Session** を選択し、Copilot の作業を確認します。Copilot が変更のために新しいセッションを開始する様子を確認してください。
3. **Back to pull request** を選択するとプル リクエストに戻れます。

   ![プル リクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を終えると、PR に新しい commit が追加されます。
5. **Files changed** タブを選択し、変更をレビューします。

問題がなくなるまで Copilot と反復できます。完了したら、PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージできます。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対応して、Copilot が作成した PR を確認しましょう。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
6. ワークフローの実行が承認待ちであることを示す表示を確認します。
7. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが追加されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名（例: **copilot/fix-8**）を `<branch-name>` に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を作成しました。これまでと同様、Copilot cloud agent に変更を依頼して反復できます。たとえば、表示する関連ゲームの数の調整や、コメント ヘッダーと TSDoc doc comment の追加を依頼できます（この Issue は custom instruction を更新する**前**に割り当てたことを思い出してください）。以前と同様、**Conversation** タブに新しいコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ custom agent が実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラスト モードと、演習 4 の Mission control で追加依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだタスクに取り組んでいる場合、PR に **[WIP]** が表示されます。その場合は Copilot が作業を終えるまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を保持する local storage の使い方
   - ハイコントラストとライト モードの CSS またはスタイル変更
   - アクセシビリティ属性（ARIA ラベル、キーボード操作など）
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
7. ワークフローの実行が承認待ちであることを示す表示を確認します。
8. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーでハイコントラストとライト モードを切り替えて、期待どおりに動作し、ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティ custom agent が、アクセシビリティのベスト プラクティスに従って機能を実装するよう Copilot をガイドしたことを確認します。アクセシビリティ上の懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** をメンションして変更を依頼できます。

## 任意の演習 - 作業をさらに委任する

Cloud agent に実際のバックログ項目を割り当てて、その間に別の作業を進めると効果的です。習慣として身につけるため、リポジトリにいくつか Issue を作成し、Copilot に割り当ててみましょう。たとえば次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを追加する
- ゲーム一覧ページにページネーションを実装する
- データアクセス helper に入力検証とエラー処理を追加する

## まとめ

Cloud agent ハーネスを完了しました。各レッスンを通じて、次のことを行いました。

- **リポジトリに含まれる custom instruction file を確認し**、cloud agent の出力にどう反映されるかを確認しました。
- **Issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **アクセシビリティ用の custom agent を作成して使用し**、ハイコントラストとライト モードの toggle を追加しました。
- **Copilot agents ページを Mission control として使用し**、作業中のアクセシビリティ セッションを監視して調整しました。
- **cloud agent のプル リクエストをレビューして改善し**、変更依頼で `@copilot` をメンションしてワークフローを承認しました。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。さらに学ぶには、ほかのハーネスも試してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、agent skill、custom QA agent、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への引き継ぎを使い、ターミナルからレビュー済みの変更を 2 つリリースします。

自分のリポジトリでは、次のような作業を試してみましょう。

- リファクタリングやテスト カバレッジに関する Issue を cloud agent に割り当てる
- 別の分野向けの custom agent を作成する
- 別の技術スタック用に `copilot-setup-steps.yml` を設定する

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: Agent を管理する][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
