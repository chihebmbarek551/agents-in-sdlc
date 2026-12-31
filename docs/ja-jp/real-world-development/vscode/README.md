---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段のコード エディターで GitHub Copilot を利用できます。Visual Studio Code (および GitHub Codespaces) で、Copilot Chat の agent mode を操作し、MCP を通じて外部ツールを接続し、カスタム エージェントを活用します。IDE を離れずに作業でき、Copilot はファイル、ターミナル、問題の全体を把握できます。

まずカスタム指示を追加し、Copilot がその指示に従う様子を確認します。次に、agent mode で UI、データ レイヤー、テストにまたがるフィルタリング機能を構築します。その後、Playwright MCP サーバーを接続し、プルリクエストを開く前に Copilot にブラウザーを操作させて機能をテストします。最後に、アクセシビリティ作業用のカスタム エージェントを確認して使い、Copilot の変更を監視し、方向付けながら反復して改善します。すべてエディターを離れずに進められます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Code でカスタム指示を追加して検証します |
| [2. Agent mode][ex2] | コード生成 | agent mode でフィルタリング機能を構築します |
| [3. Playwright MCP][ex3] | 外部ツール | Playwright MCP サーバーを使ってブラウザーで機能をテストします |
| [4. カスタム エージェント][ex4] | 専門エージェント | カスタム エージェントを確認して使います |
| [5. エージェントの監視と管理][ex5] | 監視 | エージェントの作業を監視して追加の指示を出します |
| [6. 反復][ex6] | レビュー | Copilot の作業をローカルでレビューし、次のステップを選びます |
| [オプション: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit を使う 3 つのモジュールで、モデルを準備し、エージェントをデプロイしてサイトに接続します |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランがある GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランを利用していない場合、認定学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれるため、すべてのハーネスを完了できます。

[callout-student-plan-education]: https://github.com/education/students

## 始める

**[演習 0: 前提条件から始める →][ex0]**

## レビューと次のステップ

これで必須の VS Code ハーネスは完了です。ここでワークショップを終えることもできます。

Copilot のエージェント機能をさらに確認したい場合は、他のハーネスで異なる環境から関連するシナリオに取り組めます。

- 💻 **[CLI ハーネス](../cli/)** — Plan と Autopilot モード、スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、コンテキストを引き継ぐ方法を使い、ターミナルからレビュー済みの変更を 2 つリリースします。
- ☁️ **[Cloud agent ハーネス](../cloud/)** — cloud agent への Issue の割り当て、agents ページでのセッションの監視、非同期のプルリクエストの反復に取り組みます。

ここで始めた作業を続けることもできます。[awesome-copilot][awesome-copilot] では、プロジェクトに合わせて活用できる指示ファイル、カスタム エージェント、スキルを見つけられます。

任意の拡張として、[オプション: Foundry を組み込む][foundry-toolkit]では、VS Code と Microsoft Foundry Toolkit を使ってモデルを準備し、Backer Concierge をデプロイしてサイトに接続します。

[awesome-copilot]: https://github.com/github/awesome-copilot

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
