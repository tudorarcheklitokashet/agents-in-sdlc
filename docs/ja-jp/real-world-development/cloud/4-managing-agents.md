---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善と機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクの進行状況を監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の [agents page][agents-page] では、オープンなプルリクエスト (PR) があるエージェントのタスクを確認できます。エージェントが行った操作を調べたり、実行中のセッションに追加の指示を与えたりできます。

このレッスンでは、次のことを行います。

- agents page で cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

ハイ コントラスト モードの作成をエージェントに割り当てた後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに変更しているため、同時に追加するのが合理的です。エージェントに追加の指示を出し、ハイ コントラストに加えてライト モードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認しましょう。

1. [Copilot agents page](https://github.com/copilot/agents) に移動します。
2. メイン ペインと左ペインの両方に表示されるタスク一覧を確認します。Copilot に割り当てたタスクとして、次のものがあるはずです。
    - コードベースのドキュメントの更新。
    - ゲーム変更用 API の生成。
    - Web サイトへのハイ コントラスト モードの追加。
3. 実行中のタスクを 1 つ選択し、Copilot が行った操作を確認します。次のような操作があります。
    - リポジトリのコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーを設定する。
    - タスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを表示し、追加の監視に使えます。

## cloud agent に追加の指示を出す

現在実行中のタスクを確認したので、ハイ コントラスト モードにライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。表示されるタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![mission control に表示されるアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を始めるまで数分待ちます。次のようなメッセージが表示されたら作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents page の cloud agent タスク。Steer active session while Copilot is working ダイアログが強調表示されている](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業手順に追加することを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。送信時に進行中だった手順を完了した後、新しい依頼をワークフローに組み込みます。

今回も完了まで数分かかります。その間に、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent の監視と案内を行うための中心的な場所である Copilot agents page を確認しました。mission control では、実行中および完了済みのタスクを追跡し、進行中の作業を確認し、作業範囲の変更や追加のガイダンスを依頼できます。

次の内容を確認しました。

- mission control と agents page で cloud agent のタスクを監視しました。
- 実行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプルリクエストを[反復的に改善します][next-lesson]。

## リソース

- [Copilot agents page][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復的に改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
