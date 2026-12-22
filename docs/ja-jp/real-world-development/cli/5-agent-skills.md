---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、再読み込み後にフィルタリング機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことは、コードを書くことだけではありません。これまでは、コードが動作することを手動で検証し、instruction ファイルを使って標準に従うようにしてきました。しかし、テストや lint、その他の継続的インテグレーション (CI) の作業はどうでしょうか。

こうした作業には、**agent skill** が最適です。skill は、これらの操作を適切に実行する方法を Copilot が理解するのに役立ちます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果のレポート形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では、unit test、lint、type check に `quality-checks` skill を使っています。チームは結果を読みやすくするため、レポートを改善したいと考えています。

## instruction、script、resource

Agent skill は、再利用可能なタスクの instruction、実行可能な script、補助的な resource をまとめたもので、agent は必要に応じて読み込みます。基本的には、skill 名のフォルダーと、その中にある `SKILL.md` で構成されます。Markdown ファイルには、skill の役割を定義する `name` と `description` を含む frontmatter、概要、呼び出すタイミングに関するガイダンスが記述されています。フォルダーには、skill が利用する script やその他の resource を格納するサブフォルダーを追加できます。

> [!NOTE]
> skill に追加のファイルやフォルダーは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにあるコマンドを使うため、`SKILL.md` のみで構成されています。

skill はプロジェクトの `.github/skills` フォルダーに配置して、チームで共有・再利用できるリポジトリの資産にできます。または、ユーザーの skill フォルダー `~/.copilot/skills` に配置できます。

## skill を確認する

Tailspin Toys チームが unit test、lint、type check を実行するために作成した `quality-checks` skill を確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を読みます。`description` は Copilot が skill をいつ呼び出すかを理解するのに役立ちます。
3. instruction を読み、テストと lint の手順がどのように示されているか確認します。
4. skill に **Results output formatting** セクションがまだないことを確認します。

## 変更前に skill を実行する

skill は Copilot CLI から直接呼び出すことも、自然言語で依頼することもできます。3 つのチェックを実行するよう Copilot に依頼しましょう。

1. Interactive モードのフィルタリングの会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

何を実行したのか、成功したのか、ツールが実際に何を報告したのかがわかる、より良いレポートにしましょう。レポートを作成するために skill を更新します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更を実際に試してみましょう。Copilot CLI は会話を再起動しなくても、編集した skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどとまったく同じプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- unit test、lint、type check 用の `quality-checks` skill を確認しました。
- 結果のレポート形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更は、フィルタリング機能の PR に含めます。次は、[Playwright MCP server を使って Copilot がサイトを直接操作できるようにします][next-lesson]。

## skill のその他の例

コミュニティの次の例は参考資料であり、追加のタスクではありません。

- [Agent Skills specification][skill-spec]
- [Contribution workflow: `make-repo-contribution`][contribution-example]
- [Requirements documents: `prd`][prd-example]
- [Diagrams and a bundled export script: `drawio`][drawio-example]
- [Browser testing: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
