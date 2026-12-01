---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、agent 主導の開発に使うデスクトップアプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分ですべての作業を行うのではなく、それぞれ独立した workspace で複数の agent に並行して作業を指示し、繰り返し作業を自動化するワークフロー向けに設計されています。Node.js のインストールとプロジェクトの準備ができたので、次は app をインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトを app に追加します。
- テンプレートによって用意されたバックログなど、workspace 内を確認します。
- app について知るために、簡単なチャットを試します。

## シナリオ

チームは、増え続けるバックログに取り組むために AI agent の導入を始めています。Copilot app では、issue の選択、agent の実行、変更のレビュー、プルリクエストのマージなどを一か所から指示できます。このレッスンでは、app をインストールして接続し、プロジェクトについての会話を始めます。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用してください。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずインストールします。Windows、macOS、Linux 向けのバージョンが用意されています。app をインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディングページ][download-app]を開きます。
2. 使用中のプラットフォーム向けの app をダウンロードし、ランディングページの手順に従ってインストールします。
3. インストール後、app を開きます。
4. **Sign in to GitHub** を選択し、画面の指示に従って GitHub.com または GHE.com のアカウントでサインインします。データ所在地に対応する GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、先にクラウドアカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインインガイド][ghes-sign-in]にある手順に従い、ブラウザーで app を認証します。

5. オンボーディング中にリポジトリの選択が表示された場合は、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリの選択を省略して、オンボーディング後にプロジェクトを追加することもできます。
6. テーマの選択を求められたら選び、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリが表示されているか確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた owner と repository の名前を使います。
9. サイドバーにリポジトリが表示されたことを確認します。ここで使うレイアウトでは、`tailspin-toys` などのリポジトリフォルダーが **Sessions** の下にまとめられ、個々のセッションは各リポジトリの下に表示されます。

## Workspace 内を確認する

プロジェクトを接続できたので、app の各領域を確認しましょう。サイドバーには主に次の領域があります。

- **New** — 新しい Copilot チャットセッションを開始します。
- **Pull requests** — app の GitHub ネイティブ統合を通じて、プルリクエストを表示します。app を離れずに PR を参照・絞り込み、CI 状態を確認してレビューできます。
- **Issues** — GitHub issue を表示します。issue の参照・絞り込みや、issue からのセッション開始ができます。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済み agent タスクです。todo リストや定期的なプロジェクト保守など、手間のかかる作業を任せるのに役立ちます。まとめでは次のステップとして紹介しますが、別の演習ではありません。
- **Customize** — MCP サーバー、プラグイン、skill、その他の component を追加して Copilot app の機能を拡張します。Playwright MCP の設定で使用します。
- **Chats** — 独自のブランチや workspace を必要としない、質問やブレインストーミング向けの簡易的な会話です。最初のチャットを開始すると表示されます。見当たらない場合は、**Sessions** の横にある **+** を選択して最初のチャットを始めてください。
- **Sessions** — リポジトリフォルダーと、その中の agent セッションをまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリのビューが開き、その下のセッションを選ぶと会話に戻ります。各セッションは独立した workspace で動くため、変更を競合させずに複数のセッションを実行できます。最初のセッションは星評価を追加するレッスンで開始します。

ワークショップを進めながら、workspace の使い方を学んでいきます。

> [!TIP]
> 操作方法がわからない場合や、何かを実行できるか知りたい場合は、Copilot に質問してみましょう。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどなく、Tailspin Toys も例外ではありません。テンプレートからリポジトリを作成したときに用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で、個別のセッションではなく Tailspin Toys のリポジトリフォルダーを選択します。次に、リポジトリの上部ナビゲーションで **Issues** を選択します。
2. issue 番号を決めつけず、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して内容を読みます。issue は agent セッションを開始する場所としても使えます。簡単な変更を完了した後、フィルタリングの issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。他のリポジトリの作業項目を確認する場合は、そのリポジトリを app に追加してください。

## クイックチャットを試す

app に慣れるには、*app 自体*について質問してみましょう。**クイックチャット**なら、ブランチや worktree を作成せずに質問やブレインストーミングができます。セッションを必要としない、すぐに終わる質問に適しています。

1. サイドバーで **Chats** の横にある **+** を選択して、新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを開始します。チャットの開始後に **Chats** が表示されます。
2. app がセッションをどのように使うか質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで応答を読みます。各セッションが独立した Git worktree で実行されるため、変更を競合させずに複数の agent を並行して動かせることがわかります。会話は続けることも、いつでも新しいチャットを開始することもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、workspace を確認しました。次のことを学びました。

- app をインストールして GitHub にサインインする
- GitHub リポジトリからプロジェクトを追加する
- workspace の使い方を確認し、**Issues** で用意されたバックログを見つける
- クイックチャットで、その場限りの質問をする

次は[最初の agent セッション][next-lesson]を開始し、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app で agent セッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
