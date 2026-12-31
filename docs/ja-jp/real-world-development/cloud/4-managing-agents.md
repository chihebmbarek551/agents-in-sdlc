---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直前の演習では、Copilot cloud agent にユーザー エクスペリエンスの改善と機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、これらのタスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するツールはいくつかあります。GitHub.com の[agents ページ][agents-page]もその 1 つです。この mission control では、オープンなプルリクエスト (PR) があるエージェント タスクをすべて確認できます。実行内容を調べたり、進行中のセッションを導いて作業を調整したりできます。

このレッスンでは、次の内容を学習します。

- agents ページで cloud agent のタスクを監視する。
- 進行中のセッションを導き、追加機能を依頼する。

## シナリオ

高コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加する好機だと考えました。サイトのスタイル更新と切り替え機能をすでに実装しているため、ライト モードも含めるのが自然です。エージェントに高コントラスト モードとライト モードの両方を追加してもらいましょう。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインのタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトに高コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行したタスクを確認します。次のような操作が含まれる場合があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。追加の監視に使える PR と変更ファイルが表示されます。

## Cloud agent に追加の指示を出す

実行中のタスクを確認したので、エージェントが高コントラスト モードに取り組んでいる間に、ライト モードの切り替えも追加するよう依頼します。

1. 高コントラスト モードの追加に関するセッションを選択します。正確なタイトルは、Copilot が使用した名前や作業状況によって異なります。

   ![Mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業を始めたことを示すまで数分待ちます。次の例に似たメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページで cloud agent のタスクを操作するダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを確認し、作業計画に追加することを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順が終わると、新しい依頼が作業に追加されます。

前と同じように完了まで数分かかります。その間に休憩して、ここまでに学習した内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視・誘導するための中心的な場所である Copilot agents ページを確認しました。この mission control から、進行中や完了済みのタスクを追跡し、実行された作業を確認し、進行中のタスクの範囲を変えたり追加のガイダンスを提供したりできます。

このレッスンでは、次の内容を学習しました。

- mission control と agents ページで cloud agent のタスクを監視しました。
- 進行中のセッションに追加の機能を依頼しました。

Copilot がアクセシビリティ機能を実装する間に、次は Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
