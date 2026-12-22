---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プル リクエストの自動化を学びながら、Tailspin Toys の変更を 2 つ実装、検証、リリースします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、エージェント型コーディング アシスタントとしてターミナルで GitHub Copilot を利用できるようにします。コードベースを調べ、コードを生成し、コマンドを実行して外部ツールに接続します。すべてコマンド ラインから操作できるため、グラフィカル エディターに切り替えずに作業を続けられます。

このワークショップでは、Tailspin Toys の一連のワークフローに取り組みます。

1. GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールして使い方を確認します。
2. 星評価に対象を絞った変更を加え、ブラウザーでレビューして、最初のプル リクエスト (PR) を手動でマージします。
3. フィルタリングの Issue から始め、Plan モードで方針を決め、Autopilot モードで実装してから、Interactive モードでレビューします。
4. リポジトリの instruction を更新し、フィルタリング機能に適用します。
5. 既存の `quality-checks` skill をカスタマイズし、プロジェクトのチェックに使います。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリング機能を試します。
7. 品質保証 (QA) custom agent を作成して使い、要件、カバレッジ、検証の根拠を確認します。
8. フィルタリング機能の変更全体をレビューし、フィルタリングの PR に Agent Merge を使います。
9. コンテキスト、モデル、共有、任意の cloud agent への委任に使う便利なスラッシュ コマンドを確認します。

ワークショップの焦点を絞るため、PR は 2 つ作成します。1 つ目は星評価、2 つ目は instruction、skill の更新、QA プロファイル、テストを含むフィルタリング機能です。フィルタリングと品質ワークフローでは 1 つの会話とブランチを共有するため、各ツールを学ぶ際にそれまでの作業を活用できます。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、使い方を確認します |
| [2. 星評価の追加で小さな成果を得る][ex2] | 最初の変更 | 既存の評価と null の場合の表示を追加し、最初の PR をマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で実装して Interactive でレビューします |
| [4. Custom instruction で Copilot をガイドする][ex4] | コンテキスト | instruction を確認して更新し、フィルタリングに適用します |
| [5. quality-checks skill のカスタマイズと使用][ex5] | 繰り返し可能なチェック | 既存 skill を確認してレポート形式を変更し、実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | CLI で MCP を設定し、フィルタリングの動作を確認します |
| [7. QA agent の作成と使用][ex7] | 要件とカバレッジ | 専門家プロファイルを作成して選択し、最終検証の根拠を集めます |
| [8. 機能 PR の作成とマージ][ex8] | レビューとマージ | 変更全体をレビューして PR を作成し、Agent Merge を使います |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI の機能 | コンテキスト、モデル、共有、cloud agent への任意の委任を確認します |
| [10. 振り返りと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、追加のリソースを確認します |
| [任意: Foundry を組み込む][foundry] | ホスト型 agent | モデルを準備し、カタログに基づく agent をデプロイして Web サイトに接続します |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランがある GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナルまたはコマンド ラインの基本的な操作知識

> [!TIP]
> 有料プランをお持ちでない場合、認証済みの学生は[GitHub Education][student-plan]を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、コード レビュー、Copilot CLI の機能が含まれています。

> [!NOTE]
> Copilot Business または Copilot Enterprise を利用している場合、管理者が Copilot CLI を有効にしていることを確認してください。

## 始める

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
