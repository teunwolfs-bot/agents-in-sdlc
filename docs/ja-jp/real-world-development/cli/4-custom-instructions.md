---
title: "レッスン 4 - custom instruction で Copilot をガイドする"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[Instruction file][instruction-files]には、作成するコードだけでなく、コードの構成方法も記述できます。フィルタリング機能を実装したので、Copilot が使った instruction を確認し、ドキュメント標準を追加してコードに適用しましょう。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file が、どのようにエージェントに渡されるか確認します。
- コーディング標準を確実に守るため、instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- コメントでは、コードを言い換えるのではなく、意図や分かりにくい判断の理由を説明します。
- `db/` と `src/lib/` にある export 関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を付けます。該当する場合は、差し替え可能な `db` 引数についても記述します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連コードの変更時にはコメントも最新の状態に保ちます。
- 既存のフォーマットと lint のガイダンスを維持します。

Instruction file を使い、ここで取り上げたプラクティスに沿ってタスクを進めるための情報を Copilot に渡します。

## Instruction file

Custom instruction を使うと、Copilot にコンテキストや設定を渡し、コーディング スタイルや要件を理解させられます。適切な提案やコード スニペットを得るのに役立ちます。好みのコーディング規約、ライブラリ、含めたいコメントの種類を指定できます。リポジトリ全体向けにも、特定のファイル種別やタスク向けにも instruction を作成できます。

Instruction file は次の 2 種類です。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。多くのリクエストに関係するプロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> ほかの instruction 形式とそのサポート状況は、環境によって異なります。特定の形式を使う前に、[custom instruction のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトの custom instruction file を確認する

このスターター プロジェクトには、すでに複数の instruction file があります。変更による違いを確認する前に、ファイルの内容を見てみましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭にある `applyTo` フィールドで、instruction の適用対象を決める glob を指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や既存のプロジェクト ファイルへのリンクを確認します。instruction のセットを小さく再利用しやすいファイルに分け、参考にすべき例を Copilot に示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存のファイルはよい出発点ですが、まだ改善できます。コアとなる `copilot-instructions.md` を変更して、新しく生成する TypeScript に TSDoc コメントが付くようにします。

1. `.github/copilot-instructions.md` を開き、35 行目付近にある **Code formatting guidance** というセクションを見つけます。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。instruction を保存したら、フィルタリングの会話を終了して再開し、機能のコンテキストを保ったまま新しいガイダンスを読み込ませます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI が会話を自動的に保存します。
2. `game-filters-cli` ブランチでリポジトリのルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択肢が表示されたら、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して、変更された TypeScript ファイルを確認します。新しく追加された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot が instruction file からコンテキストを取得する方法を確認し、custom instruction を使って機能を更新しました。具体的には、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file がエージェントに渡される仕組みを確認しました。
- コーディング標準を守れるよう instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、再利用可能な quality-checks skill をカスタマイズして実行し、lint とテストが一貫して行われるようにします。[次のレッスン][next-lesson]に進みましょう。

## リソース

- [Copilot CLI の custom instruction を追加する][instruction-files]
- [custom instruction のサポート][custom-instructions-support]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
