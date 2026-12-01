---
title: "レッスン 2 - 星評価を追加する: まずは小さな変更から"
description: "GitHub Copilot app で最初の agent セッションを開始し、ゲームカードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認し、クイックチャットも試しました。次は **agent session** を開始し、プロジェクトに最初の変更を加えます。小さな変更から始めましょう。各ゲームのデータには星評価が含まれていますが、ホームページのゲームカードには表示されていません。agent に表示を依頼し、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- agent session を開始して、セッションの構成を学びます。
- プロジェクトに小さく対象を絞った変更を加えるよう agent に依頼します。
- workspace の差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲームカードにはタイトル、カテゴリ、publisher、説明しか表示されていません。準備運動として、各カードに既存の評価を表示するよう agent に依頼します。小さく自己完結した変更なので、最初のセッションに適しています。

## セッションの構造

**Session** は、独立した workspace で動く agent との会話です。各セッションに**専用の Git worktree とブランチ**が割り当てられるため、変更を競合させずに、あるセッションで機能を追加しながら別のセッションでバグを修正できます。セッションはサイドバーにリポジトリごとにまとめて表示されます。セッションを選ぶと切り替えられます。

セッション内には、agent との**会話**、ファイルを調査・編集する agent の**tool 操作**、差分が付いた**変更ファイル**の一覧が表示されます。

## セッションを開始して変更を依頼する

プロジェクトを調べて機能を実装するため、新しいセッションを開始しましょう。[app のセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用にセッションを作成し、変更を依頼します。

1. GitHub Copilot app に戻るか、起動します。
2. サイドバー上部にある **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプトボックスの下で **new working tree** と **Interactive** mode を選びます。次のプロンプトを使って変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、Copilot にプロンプトを送信します。

Copilot app はプロジェクトの分離されたコピーである新しい worktree を作成してから作業を始めます。次にプロジェクトを調べ、新機能の追加に必要な変更対象ファイルを見つけてコードを作成します。Copilot app で新機能を追加できました。

## 差分をレビューする

AI が生成した変更は、どれほど小さくてもマージ前にレビューします。Copilot app 内で変更を確認しましょう。

1. app の右上隅にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選択し、変更ファイルとその差分を確認します。

    ![Create PR ボタンの右にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームカードを表示する中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価がある場合は表示し、`starRating` が `null` の場合は "No rating yet" にフォールバックする、次のような小さなブロックが追加されているはずです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは確定的ではないため、実際のコードは上記と異なる場合があります。似た動作になっているか確認してください。

## 変更を確認する

ブラウザーを開く前に、agent が実行した自動チェックの結果をレビューします。数値の `starRating` と `null` の場合の代替表示を test が確認していることを確かめます。前提条件が不足していたり、チェックがスキップされていたりする場合、成功とは見なせません。インストールを求められた場合は内容を確認してから承認します。

コードを読むだけで動作すると判断するのではなく、Copilot に Web サイトを開かせて、更新された UI を確認します。サイトを起動して、ブラウザーキャンバスで開くよう依頼します。

> [!TIP]
> Canvas は Copilot app 内で使えるインタラクティブな widget です。後のレッスンでは custom canvas を確認して自分でも作成します。ここでは組み込みのブラウザー canvas を使います。

1. 次のプロンプトを使い、アプリを起動してブラウザー canvas でページを開くよう Copilot に依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 数分以内にアプリが起動し、Copilot app 内にブラウザーウィンドウが開きます。
3. 評価があるゲームカードに、5 点満点の評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトを使い、このセッションで起動した開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。新しいコードを既存のコードベースにマージするプルリクエスト (PR) を作成しましょう。

1. 右上隅にある **Create PR** を選択します。
2. 認証を求められた場合は、**Sign in with your browser** を選択して手順に従います。
3. PR を作成する前に対応する issue を用意するというリポジトリポリシーを Copilot が説明した場合は、その手順に従うことを確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビューペインでプルリクエストを開きます。ここで PR をレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app で最初の変更をリリースしました。次のことを行いました。

- agent session を開始し、セッションの構成を学びました。
- ゲームカードに小さく対象を絞った変更を加えるよう agent に依頼しました。
- workspace の差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を作成し、チェックをレビューして、明示的にマージしました。

次は[フィルタリング issue から始め、Plan と Autopilot mode を使って][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot app で agent session を操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
