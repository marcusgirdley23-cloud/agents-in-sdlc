---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instruction、skill 更新、QA プロファイル、test をまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) プロファイル、test は、1 つのブランチに保存されています。まとめてレビューして、プルリクエストを作成しましょう。星評価のプルリクエスト (PR) は自分でマージしました。今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は機能、instruction の更新、skill の更新、QA agent をいくつかの PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質確認の一連の作業を 1 つの session とブランチで進め、すべての変更をこの PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージのライフサイクルを自動化する方法を学びます。
- 機能の PR 全体と検証結果を確認します。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルタリングの作業では、Copilot を使って機能の計画、実装、検証を行いました。Tailspin Toys は、マージの承認を開発者の管理下に置きながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージするまでに必要な残りの作業を自動化します。有効にすると、app の session が PR を読み取り、失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要な場合の rebase など、マージを妨げているものに対処します。GitHub が許可すると、PR をマージします。バックグラウンドで実行され、app の再起動後も続き、プルリクエストのマージが完了すると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその役割を任せることもできます。ただし、コードの編集やマージを許可するには、引き続き明示的な承認が必要です。マージ権限を与える前に、Agent Merge が行う作業と許可する操作を確認してください。

## Agent Merge で PR を管理する

コードの作成とレビューが済んだので、Agent Merge に PR のプロセスを任せましょう。

1. agent picker で **Default agent** を選択します。
2. **Create PR** の横にある dropdown を選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択し、処理を開始します。dropdown の項目を選んだだけでは開始されません。

Agent Merge の処理が始まります。次の作業を実行します。

- タイトルと説明を付けてプルリクエストを作成します。
- issue からセッションを開始した場合は、説明の本文で関連 issue に言及します。
- rebase を行い、ターゲットブランチとのマージ競合に対処します。
- CI を監視し、すべてのチェックが成功することを確認します。
- 他の開発者や Copilot code review からのフィードバックを監視し、コメントを解決するために更新します。
- 必要に応じて、すべての処理が成功した後に PR を自動的にマージします。

すべての条件を満たしたら、Agent Merge に PR もマージさせましょう。

5. PR の差分と検証結果をレビューしてから、マージ権限を許可します。
6. **Agent Merge** の横にある dropdown を選択します。
7. **Merge pull request** の横にチェックマークがあることを確認します。
8. agent に明示的にマージを依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進行状況を確認し、報告されたブロッカーに対処します。続行前に、PR の状態が **Merged** であることを確認します。マージ権限が有効になっていることや、agent が実行中であることだけではマージ完了の確認になりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行前にブロッカーを解消してください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストの作成など、開発プロセスの複数の作業を自動化しました。次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する方法を学びました。
- 機能の PR 全体と検証結果を確認しました。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存の canvas を使ってトリアージ canvas を作成][next-lesson]し、agent と一緒に作業を確認、計画、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
