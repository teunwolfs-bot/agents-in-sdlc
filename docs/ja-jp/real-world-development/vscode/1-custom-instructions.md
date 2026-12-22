---
title: "演習 1 - Custom instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。Copilot に特定のコンテキストを渡す方法はいくつかあります。重要な方法の 1 つが[Instruction file][instruction-files]です。instruction file を使うと、コード生成のガイダンスを伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準がどのように Copilot に伝わるか確認します。
- 現在の instruction を使い、フィルタリング用の最初のデータ スライス（publishers helper）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトをもう一度実行し、生成されたコードに新しい標準が反映される様子を確認します。
- instruction の更新とフィルタリング用のコードを `main` に commit し、次の演習で Copilot が更新されたガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードが、設定した標準から外れることがあります。Copilot は確率的に動作します。この演習の目的は、instruction を更新した後の傾向の変化を確認することであり、出力を 1 文字単位で一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- データ レイヤーには常に単体テストが必要です。
- UI はダーク モードにし、現代的な印象にします。
- TSDoc の doc comment 形式でコードにドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使い、ここで取り上げたプラクティスに沿ってタスクを進めるための情報を Copilot に渡します。

### Custom instruction

Custom instruction は、Copilot にコンテキストや設定を渡し、コーディング スタイルや要件を理解させる機能です。関連性の高い提案やコード スニペットを得るのに役立ちます。好みのコーディング規約、使用するライブラリ、含めたいコメントの種類を指定できます。リポジトリ全体向けにも、特定のファイル種別やタスク向けにも instruction を作成できます。

Instruction file は次の 2 種類です。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。使用する技術スタック、作成中のものの概要、ベスト プラクティス、その他の全般的なガイダンスなど、多くのリクエストに関係するプロジェクト レベルの情報を記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語や、UI コンポーネントの作成、単体テストの追加などのタスクに関するガイドラインを指定できます。

> [!NOTE]
> IDE で作業している場合、instruction file は Copilot Chat でのコード生成にのみ使用されます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と `applyTo` frontmatter 付きの `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使った instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。ただし、サンプル プロジェクトの例は代表的な方法を示しています。要点は次のとおりです。

- `copilot-instructions.md` には、作成中のもの、プロジェクト構造、全般的なコーディング標準など、プロジェクト レベルのガイダンスを記述します。
- `*.instructions.md` ファイルは、ファイル種別（単体テスト、Astro コンポーネント、データ レイヤー）や特定のタスク向けに具体的な instruction を提供します。
- 自然な言葉で、明確にガイダンスを記述します。コードの望ましい例と望ましくない例も示します。

Instruction file の作成方法にも、AI の使い方にも、唯一の正解はありません。試行錯誤しながらプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file のセットを用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多くの種類のタスクに対応するファイルがあります。
>
> Copilot に instruction file を作成してもらうこともできます。各 surface での方法は異なります（例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。関連する場合は、作業中の surface のレッスンで説明します。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot]には、instruction file、custom agent、その他のリソースが集められています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリに含まれている instruction file を読んでみましょう。中核となる `copilot-instructions.md` が 1 つあり、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて中を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドには、instruction の適用対象を決める glob（リポジトリのルートからの相対パス）が指定されています。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象になります。
5. このプロジェクトの単体テスト作成に関する instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールし、`unit-tests.instructions.md` などの instruction file や、プロジェクト内の既存ファイルへのリンクを確認します。大きな instruction を小さく再利用しやすいファイルに分け、コード生成時に参考となる例を Copilot に示せます。（ここにあるパスはリポジトリのルートではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順では、TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ここではベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。重要な箇所では手順内で説明します。

Custom instruction の効果を確認するため、まずは現在の instruction を使ってプロンプトを送信します。その後、instruction を更新し、同じプロンプトをもう一度送信して違いを確認します。

1. 前の演習で開いたエディター タブをすべて閉じ、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に知らせます。
3. Chat ビューの agent ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューの agent picker の画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べてコードを更新します。helper とテストの両方に変更が加わる場合があります。
6. 提案された helper が、第一引数に `db` client を取り、型付きの publishers 配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**含まれていない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加することがあります。その場合も問題ありません。instruction を更新した後に一貫性が向上することが、この演習のポイントです。

## リポジトリ全体の標準を追加する

前述のとおり、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供するファイルです。コード提案の質を高めるため、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。ここにはコーディング標準が記載されていますが、コード内ドキュメントのルールがありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の Markdown 行を追加します。これにより、Copilot にファイル コメント ヘッダーと TSDoc doc comment を追加するよう指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たとおり、instruction file は全般的なガイダンスを記述するリポジトリ レベル（`.github/copilot-instructions.md`）にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` としても作成できます。今回追加した doc comment ルールのように、プロジェクト全体に適用する標準にはリポジトリ レベルのファイルが適しています。

## プロンプトをもう一度実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をリセットします。
2. `src/lib/publishers.ts` をもう一度選択し、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習の基礎となるコードに適用できました。

## Instruction とブランチを commit、push する

Instruction file も、ほかの資産と同じようにソース管理します。変更を commit してブランチをリポジトリに push しましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドを実行し、instruction と helper の変更を確認します。

   ```bash
   git status
   ```

3. ターミナルから instruction と helper の基礎コードを stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更（テストなど）が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチを push したので、プル リクエストを作成してバックログのドキュメント標準に関する Issue と関連付けます。手動でも作成できますが、接続済みの GitHub ツールを使って Copilot に依頼しましょう。Issue を探し、Issue をクローズする PR を作成してから、マージします。

> [!NOTE]
> この演習では初めて Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートでは GitHub のツールがすでにワークスペースに接続されています。初回に Copilot がツールを使うと、VS Code から GitHub へのサインインを求められることがあります。画面の指示に従ってください。後の演習では、この接続で使われる Model Context Protocol について学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関係する Issue を探し、現在のブランチから PR を作成して、instruction の変更と publishers helper の基礎コードの両方を記載するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot が GitHub 上で操作することを **Allow** するよう求められたら、コマンドを確認して適切に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージし、ブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 上の操作やシェル コマンドを実行することを **Allow** するよう求められたら、コマンドを確認して適切に **Allow** を選択します。

GitHub Copilot の支援を受けて、プル リクエストを作成してマージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを得る方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の instruction を使ってコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトをもう一度実行し、提案されたコードに標準が反映される様子を確認しました。
- instruction の更新と helper の基礎コードを `main` に commit し、次の演習で使えるようにしました。

次は、[agent mode][next-lesson]で Copilot にコードベース全体の新機能を追加してもらい、instruction を実際に使います。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
