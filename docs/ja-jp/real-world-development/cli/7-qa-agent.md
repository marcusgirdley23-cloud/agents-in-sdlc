---
title: "レッスン 7 - QA agent を作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザー上のフィルタリング機能を確認しました。次は、これらの機能を明確な QA プロセスを持つ custom agent にまとめます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool と連携する方法を確認します。
- 再利用可能な品質保証用プロファイルを作成して確認します。
- QA agent を選択し、フィルタリングの issue に照らして報告内容を確認します。

## シナリオ

Tailspin Toys では、プルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザー上の動作を一貫して確認したいと考えています。custom agent を使うと、この QA プロセスを調整し、再利用できるレポートを作成できます。

## Custom agent とは

Custom agent は、Markdown のプロファイルで定義する Copilot の特化版です。プロファイルには agent の目的、指示、利用可能な tool を記述します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を説明します。`quality-checks` skill は繰り返し実行するチェックをまとめます。Playwright MCP はブラウザー操作用の tool を提供します。QA プロファイルは、要件を評価して結果を報告するために、Copilot がこれらの機能をどう使うかを示します。既存の機能を置き換えたり、別の会話を必要としたりするものではありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用可能な QA プロファイルを Copilot に作成してもらいます。プロファイルには QA が実行するチェックと、守るべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive mode であることを確認します。
2. default agent に新しい custom agent の作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しい agent を使う前に、Copilot が意図した QA ワークフローと制約をプロファイルに含めたか確認します。これにより、検証だけを依頼したのに不完全な agent や広範囲の agent が機能まで変更するのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は任意ですが、含めると agent の表示名が明確になります。
3. プロファイルの指示を読み、QA が要件を確認し、リポジトリの instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使うことを確認します。
4. QA が根拠を示して報告し、実装コードを変更する前に確認を求め、変更を commit したりプルリクエストを開いたりしないことを確認します。
5. 必要な役割や制約が欠けていたら、続ける前に default agent に修正を依頼します。

## Issue をもとに QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。プロファイルを作成した後、同じフィルタリングの会話を再開し、QA を選択します。issue と計画の決定事項をコンテキストとして使えます。

1. 次のプロンプトで agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりの agent は、利用可能な agent の一覧に表示されないことがあります。それでも、上記のコマンドで有効にできます。

2. 次のプロンプトを送り、QA agent に機能をレビューしてもらいます。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 完了したら、作成されたレポートを確認します。

## まとめと次のステップ

再利用可能な専門的な役割をワークフローに追加し、その成果をレビューしました。このレッスンでは、次のことを行いました。

- custom agent が instruction、skill、MCP tool と連携する方法を確認しました。
- 再利用可能な品質保証用プロファイルを作成して確認しました。
- QA agent を選択し、フィルタリングの issue に照らして報告内容を確認しました。

これで、実装、skill の更新、QA プロファイル、test、検証レポートが揃いました。次はそれらを[機能 PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
