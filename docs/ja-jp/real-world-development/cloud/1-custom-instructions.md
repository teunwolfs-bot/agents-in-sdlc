---
title: "演習 1 - Custom instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[Instruction file][instruction-files]を使うと、何をするかだけでなく、どのように作業するかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準がどのように Copilot に伝わるか確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub Issue に対して非同期に作業するため、リアルタイムの比較が困難です。このハーネスの後半で cloud agent が作成したプル リクエストをレビューすると、instruction file の影響を確認できます。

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

## リポジトリ全体の標準を追加する

ここで行う編集は、コード内の TSDoc doc comment とファイル レベルのコメント ヘッダーを必須にする、プロジェクト全体向けのルールを追加することです。cloud agent は、このハーネスの後半で割り当てられる Issue に取り組むとき、このルールを読み込みます。

編集する前に、作業用ブランチを準備します（cloud agent は Issue の対象ブランチから instruction を読みますが、ここでは変更を整理して commit します）。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## Instruction の更新を commit、push、マージする

cloud agent は、Issue が対象とするブランチの instruction file を読み込みます。次の演習で Copilot に Issue を割り当てると、Copilot は `main` からブランチを作成します。そのため、cloud agent が新しい instruction を読み込めるように、`main` に変更をマージする必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを開いてマージします。次の演習で割り当てる Issue に取り組むとき、cloud agent はこの instruction を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチの作成を省略して `main` に直接 commit できます。実際のプロジェクトで行う方法に合わせて、この手順ではブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。このハーネスの後半で cloud agent が作成するプル リクエストをレビューすると、その標準が適用されたことを確認できます。

次は、初めての Issue を Copilot cloud agent に割り当てます。[次のレッスン][next-lesson]に進みましょう。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
