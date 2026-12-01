---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザーエクスペリエンスの改善と機能追加を目的に、Copilot cloud agent に 3 つの異なるタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェントページ][agents-page]では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに指示を追加して作業を導いたりできます。

このレッスンでは、次のことを行います。

- エージェントページで cloud agent のタスクを監視します。
- 進行中のセッションに指示を送り、機能追加を依頼します。

## シナリオ

ハイコントラストモードの作成を agent に依頼した後、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに更新しているため、一緒に実装するのが自然です。エージェントの作業に指示を追加し、ハイコントラストモードとライトモードの両方を実装するよう依頼します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。割り当てた次のタスクが表示されます。
   - コードベースのドキュメントを更新する
   - ゲームの変更に使う API を生成する
   - Web サイトにハイコントラストモードを追加する
3. 実行中のタスクを 1 つ選択し、Copilot が実行した作業を確認します。次のような作業が含まれます。
   - リポジトリからコードをチェックアウトする
   - Copilot の作業環境を作成する
   - MCP サーバーを設定する
   - 割り当てられたタスクを完了するための作業を行う

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを見て、追加の監視ができます。

## Cloud agent に指示を追加する

実行中のタスクを確認できたので、ハイコントラストモードの作業中にライトモードも追加するよう Copilot に依頼しましょう。

1. ハイコントラストモードの追加に関するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![mission control に表示されたアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、セッションを数分間確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページで「Steer active session while Copilot is working」ダイアログが表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを確認し、作業に取り入れる様子を確認します。

## Copilot に作業を続けてもらう

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順を終えた後、新しい依頼を作業に取り入れます。

今回も数分かかります。待っている間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視・誘導するための中心的な場所である、Copilot agents ページについて学びました。mission control では、進行中・完了済みのタスクを追跡し、実行中の作業をレビューしたり、進行中のタスクの範囲を変更したり、追加の指示を送ったりできます。

次のことを確認しました。

- mission control とエージェントページを使って cloud agent のタスクを監視する
- 進行中のセッションに指示を送り、機能追加を依頼する

Copilot がアクセシビリティ機能に取り組んでいる間に、[Copilot が作成したプルリクエストを改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
