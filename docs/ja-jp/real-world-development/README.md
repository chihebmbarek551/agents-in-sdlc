---
slug: ja-jp/real-world-development
title: "実践的な開発"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成したアプリケーション、共有バックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を試します。変更の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントを使った作業管理を反復して行います。

## シナリオ

架空の企業 Tailspin Toys で開発者として働きます。同社は開発者をテーマにしたボードゲームのクラウドファンディングを運営しています。チームのバックログは GitHub Issue として登録されており、すぐに着手できます。機能作業にはフィルタリングとページネーション、品質改善にはアクセシビリティとコーディング標準などがあります。

## 作業環境を選ぶ

GitHub Copilot は、どの環境でも利用できます。作業方法に合った環境を選んでください。各ワークショップではそれぞれセットアップを行い、共通の Tailspin Toys シナリオを使います。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使います。Plan と Autopilot モード、指示、スキル、カスタム エージェント、Playwright MCP、Agent Merge、便利なスラッシュ コマンドを試します。

### [GitHub Copilot app][app]

デスクトップ アプリで、エージェント セッションの並列実行、セッション モードの切り替え、Canvas での共同作業、GitHub Issue とプルリクエストの管理を行います。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業を導き、進捗を監視して、作成されたプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使います。エディターを離れずに、Copilot Chat の agent mode、MCP サーバー、カスタム エージェントを利用できます。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
