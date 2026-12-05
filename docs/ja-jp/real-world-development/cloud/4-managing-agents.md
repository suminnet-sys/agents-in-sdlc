---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、Copilot cloud agent に、ユーザー エクスペリエンスの改善と機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがいくつもあります。このミッション コントロールでは、オープンなプルリクエスト（PR）を持つすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 実行中のセッションに指示を送り、機能を追加で依頼します。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加するよい機会だと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業をすでに進めているためです。ハイ コントラストに加えてライト モードも実装されるよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の領域に表示されるタスク一覧を確認します。割り当てたタスクとして、コードのドキュメント更新、ゲームを変更する API の生成、Web サイトのハイ コントラスト モード追加などが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリからのコードのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するための各種操作などが含まれます。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト（PR）領域も確認します。PR と変更されたファイルを見て、追加で監視できます。

## Cloud agent に指示を追加する

実行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

   ![ミッション コントロールに表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot agents ページのタスク画面。作業中のセッションへの追加指示ダイアログが強調表示されている](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業計画に追加したことを確認します。

## Copilot の作業を待つ

前と同じように、Copilot は更新されたタスクに取りかかります。プロンプトを送信した時点で作業中だった手順を終えた後、新しい依頼を作業の流れに取り込みます。

完了まで数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent の監視とガイドに使う中心的な場所である Copilot agents ページを確認しました。ミッション コントロールを使うと、進行中および完了したタスクを追跡し、作業をレビューし、進行中のタスクの範囲や追加のガイダンスを変更できます。

次の概念を確認しました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視しました。
- 実行中のセッションに指示を送り、機能の追加を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成したプルリクエストを反復して改善する][next-lesson]方法を確認します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
