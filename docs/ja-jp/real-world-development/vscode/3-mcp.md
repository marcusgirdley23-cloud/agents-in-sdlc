---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agents →][next-lesson]

Agent mode を使ってフィルタリング機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認しましょう。アプリを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しいツールを提供する仕組みを学びます。
- Playwright MCP サーバーを workspace に追加します。
- Copilot に Playwright MCP サーバーを使わせて、ブラウザーでフィルタリング機能を手動テストします。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

Agent mode は、エディターの外にあるツールを利用できると、さらに強力になります。Model Context Protocol (MCP) は Copilot が外部ツールにアクセスするための標準的な方法で、agent が外部のツールやサービスと通信できるようにします。

![agent mode の内部構造と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI agent は外部のツールやサービスと通信できます。MCP により、AI agent はリアルタイムに外部ツールやサービスとやり取りし、resource を使って最新情報にアクセスしたり、tool を使ってユーザーに代わって操作したりできます。

これらの tool や resource は MCP サーバーを介して利用します。MCP サーバーは AI agent と外部ツール・サービスの橋渡しをします。既存の API や npm package などのローカルツールとの通信を管理します。各 MCP サーバーは、AI agent が利用できる別々の tool と resource のセットを提供します。

広く使われている MCP サーバーには、次のようなものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を利用できます。AI agent は新しいリポジトリの作成、既存リポジトリの更新、issue やプルリクエストの管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。AI agent は Web ページへの移動、フォームへの入力、ボタンの選択などを実行できます。

ほかにもさまざまな tool や resource を利用できる MCP サーバーがあります。GitHub は、エコシステム内のサーバーを見つけやすくし、貢献を促進するために [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP サーバーを他の依存関係と同じように扱ってください。使用前にソースコードを確認し、発行元を検証し、セキュリティ上の影響を検討します。信頼できる MCP サーバーのみを使用し、機密リソースや操作へのアクセスを許可するときは注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code workspace から利用できる MCP サーバーを設定します。

1. codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` 設定はプロジェクトテンプレートに含まれています。そのため、前の演習で Copilot がバックログの issue を参照できました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使っているため、ローカルにインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot が tool を初めて使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に、2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot が操作できるブラウザーを提供します。機能をテストするために使います。

1. `.vscode/mcp.json` で `github` と並べて `playwright` の設定を追加し、ファイルが次のようになるようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートサーバーの `github` とは異なり、`playwright` は**ローカル**サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグは Playwright を画面表示なしで実行します。デスクトップ画面がない codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトはエンドツーエンドテストに Playwright を使っているため、通常はブラウザーがすでにインストールされています。Copilot がブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行してからもう一度試してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて**起動します。Copilot がサーバーの tool を初めて使うときに、VS Code がサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` 設定の上に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認されたら、設定を確認して信頼することを選択し、サーバーを起動します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot が tool を初めて使うときに VS Code が起動し、信頼するか確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は Copilot に実際のブラウザーを提供します。アプリを自分で操作して確認する代わりに、agent がページを開き、移動し、フィルターを適用し、結果を読み取って要約します。会話を離れずに機能が期待どおり動作するかを確かめる、素早い方法です。

Playwright MCP サーバーは、スクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使います。agent は、支援技術と同じように、構造化されたラベル付きの要素（ボタン、リンク、リスト項目など）をもとに判断します。そのため、機能の簡単な確認がアクセシビリティの基本チェックにもなります。

サーバーを接続し、アプリを実行した状態で、Copilot に次のプロンプトを送り、作成したフィルタリング機能をテストします。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。issue の受け入れ条件と照らし合わせて報告を確認してください。問題がある場合は、プルリクエストを開く前に追加の質問をするか、コードの修正を依頼します。

> [!NOTE]
> このテストには、`http://localhost:4321` でアプリが実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動してください。Copilot が Playwright MCP サーバーを初めて使うときに、ブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからないと報告されたら、`npx playwright install chromium` を実行するよう依頼して、もう一度試してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームでレビューするためにプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを使って commit メッセージを生成します。

   ![変更内容が表示された Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## プルリクエストを作成する

github.com や GitHub command-line interface (CLI) など、プルリクエストの作成方法はいくつかあります。ここでは GitHub Copilot に作成を依頼します。関連する issue を見つけ、issue に関連付けられた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. agent dropdown で **Agent** が選択されていることを確認します。Copilot が GitHub の tool を使えるようにします。
3. 次のプロンプトを送信し、PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報の取得や操作を Copilot に許可します。GitHub tool の初回利用時に GitHub の認証を求められたら、案内に従ってください。
5. Copilot が issue を検索して、正しい issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストをレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しい tool を提供する仕組みを学びました。
- Playwright MCP サーバーを workspace に追加しました。
- Playwright MCP サーバーを使い、リリース前にブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成しました。

MCP サーバーを使って機能を*テスト*しましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティレビューなど、対象を絞った作業を効率化する[custom agent][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
