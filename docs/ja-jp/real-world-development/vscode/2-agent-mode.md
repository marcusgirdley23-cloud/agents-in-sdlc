---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数ファイルの変更や test の実行が必要です。開発者は、関連ファイルを探し、変更し、test を実行し、問題をデバッグして、変更漏れに気づけばさらに修正する、という作業を繰り返します。

このような作業に役立つのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内で、より自律的に作業するように設計されています。開発者と同様に、まず既存のプロジェクト構成を調べ、必要な変更を行い、test などのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。Agent mode は IDE 内で作業し、素早くフィードバックを受けながら対話できます。Cloud agent はチームメンバーのように非同期で作業し、issue とプルリクエストを通してやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数ファイルにわたって連携した変更を行う方法
- GitHub Copilot Agent Mode が UI とデータレイヤーに新機能を実装する方法
- Copilot Agent Mode が生成した変更と test をレビューしてからコードベースにマージする方法

## シナリオ

ゲームの数が増えてきたため、ユーザーがカテゴリや publisher で絞り込めるようにします。前の演習では publishers helper を追加しました。次は Copilot Agent Mode を使って、残りのデータレイヤー、UI、test の作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認しましょう。

この Web サイトは、ボードゲーム向けの開発者テーマのクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。サイトは単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接クエリします。別個のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス helper は `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う小さなスコープ付き Astro `<script>` を使います。

### Web サイトを起動する

Web サイトを簡単に実行できるよう、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. codespace に戻ります。前の演習後なので、`main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示されたら、**x** を選択して閉じます。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を選択するとき、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押したままにします。

> [!NOTE]
> codespace では、Codespace ターミナルの localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは Web サーバーをホストする codespace へのプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認できます。主な機能は次のとおりです。

- **ホームページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、publisher、カテゴリなどの詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。必要な手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善しましょう。最初にバックログを確認します。テンプレートからプロジェクトを作成すると、issue のバックログも自動的に作成されます。GitHub Copilot に項目を表示してもらいましょう。

1. Chat ビューの agent dropdown で **Agent** を選択します。**Agent** は自律的に計画を立て、複数ファイルに変更を加え、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップ作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。提案されるコードに一貫性を持たせ、快適に学習できることを期待しています。ただし、LLM は確率的に動作するため、ワークショップの例とは異なる提案が表示されることがあります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスク自体は完了できるはずです。

3. 次のプロンプトを送信し、バックログの issue を Copilot に確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot が、ユーザーに最も役立つ項目を考えて優先順位を付けていることを確認しましょう。

## Instruction file を確認する

Copilot にコードを生成させる前に、作業のコンテキストを伝える instruction file を確認します。Web サイトに機能を追加する方法を説明する [user interface (UI)][ui-instructions] ファイルを使います。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の進め方に関する全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - component 設計、テスト容易性、アクセシビリティの原則
   - 各種ファイル向け instruction file へのリンク:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Instruction file から、他の instruction file やプロジェクト内のファイルを参照できます。パスは instruction file の場所からの相対パスです。指示を再利用したり、複雑な内容を扱いやすい小さな部分に分けたり、Copilot が参考にできる例やテンプレートを示したりできます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくともアプリケーションの 3 か所を更新します。

- データレイヤー (`src/lib/`) に残りのフィルタリングロジックを追加または調整する
- フィルタリング動作の test を追加または更新する
- ゲーム一覧ページにフィルタリング UI を追加する

さらに、コードベースにマージする前に test を実行し、すべて成功する必要があります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、instruction file を指定します。

   ![UI instruction file を選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログにある関連 issue の要件に基づいて機能を実装するよう、次のプロンプトで依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、必要な機能に関連するファイルを探す様子を確認します。データレイヤーの helper、UI、test が見つかり、ファイルの変更と test の実行が始まります。

   ![Copilot がプロジェクトファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、test の実行などを行います。タスクやコードベースの複雑さによっては、数分かかることがあります。作業中、コードエディターに **Keep** と **Undo** が表示される場合があります。完了するとすべての変更に対する **Keep** または **Undo** が表示されるので、作業中に選択する必要はありません。

7. Copilot に促されたら **Continue** を選択して test を実行します。

   ![test の実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、test が失敗したりする場合があります。問題ありません。Copilot はタスクを完了してエラーがないと判断するまで、コード生成と test を繰り返します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を確認します。
11. すべてが動作し、コードのレビューも完了したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot Agent Mode が UI とデータレイヤーに新機能を実装する方法
- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、連携した変更を行う方法
- Copilot Agent Mode が生成した変更や test をレビューしてからコードベースにマージする方法

次は [Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### 追加の演習 — ページ分割を実装する

ゲームの数が増えると、ページ分割が必要になります。この演習で学んだことを使い、Copilot にページ分割機能の実装を依頼します。次の点を検討してください。

- 既存の instruction file を使うなど、既存のベストプラクティスに従う。
- ページサイズをユーザーが選べるようにするか、固定値にするかなど、ページ分割の方法を検討する。
- 希望どおりの実装になるよう、Copilot に必要なガイダンスをプロンプトに含める。
- GitHub Copilot にコンテキストを伝えて変更を依頼し、繰り返し改善する。これは Copilot を使うときの通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
