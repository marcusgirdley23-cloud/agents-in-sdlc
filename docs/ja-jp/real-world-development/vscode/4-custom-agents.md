---
title: "演習 4 - Custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agents とは

GitHub Copilot の [custom agent][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置いてエージェントを定義し、特定の作業を効果的に行うための指示、ベストプラクティス、コーディングパターン、専門知識を Copilot に伝えます。チームの知識を再利用できるエージェントとしてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディングプラクティスに従うセキュリティエージェント、テストパターンを統一するテストエージェントなどを作成できます。

Custom agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの振る舞い、専門分野、指示を記した Markdown のプロンプトが必要です。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept]には、役割が一部重なるところがあります。どちらも主に Markdown ファイルで定義し、AI に作業方法を指示します。最も分かりやすい違いは、**custom agent が作業者、skill がツール**であることです。

Custom agent は独自のコンテキストウィンドウを持ち、作業の一環として skill（ほかの agent も含む）を調整するように設計されています。このラボでは、アクセシビリティ用の custom agent がアクセシビリティガイドラインに沿ってサイトをレビュー・更新します。その作業の一部として、プルリクエストワークフローを実行する skill や、テストを実行・管理する skill を呼び出すこともできます。

> [!NOTE]
> Custom agent の作成に唯一の正解はありません。AI を使う他の作業と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにしたいと考えています。最近のユーザーフィードバックでは、テキストと背景色のコントラストが不十分なため、現在のダークテーマが読みにくいという意見がありました。このアクセシビリティの課題に対応するため、デザインチームはユーザーが切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なので、できるだけ早く実装したいと考えています。custom agent を使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ用 custom agent を確認します。
- Copilot Chat でアクセシビリティ agent を使い、ハイコントラストモードを実装します。

## アクセシビリティ用 custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのように導くか確認しましょう。

codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しいブランチを作成します（演習 3 のフィルタリング PR とは分けておきます）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の項目を確認します。
   - アクセシブルな Web サイトのコード生成を担当する際の基本事項
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある問題や間違い

## Copilot Chat で custom agent を使う

VS Code では、`.github/agents` に定義された custom agent が Copilot Chat ビュー下部の agent dropdown に表示されます。custom agent を選択すると、その agent の指示と tool を使うチャットセッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。必要な手順で説明します。

1. Chat ビューの agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agent dropdown を選択します（選択中の agent が表示されます。既定では **default** です）。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. アクセシビリティ agent に次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始します。コードベースを調べ、変更を提案して、プロジェクトファイルに編集を適用します。各編集はファイルパスと差分とともにチャット内に表示されます。
6. 編集が適用されると **Files changed** の表示が更新され、このセッションで agent が変更したファイルを確認できます。

> [!NOTE]
> この作業には数分かかることがあります。Copilot はリポジトリに実際の変更を加えています。作業中に Astro component、CSS、関連 test などの既存ファイルを編集します。

次の演習では、進行中の作業をレビューして指示を追加します。

## まとめと次のステップ

特定のタスクや分野に合わせた AI アシスタントである、GitHub Copilot の [custom agent][custom-agents]について学びました。custom agent を使えば、チームの知識や標準を再利用できる形でまとめ、Copilot が作業をより効果的に進めるための指針にできます。

次のことを確認しました。

- custom agent の定義方法
- Copilot Chat の agent mode で custom agent を使う方法

次は [agent の作業を監視して誘導][next-lesson]します。変更を確認し、同じセッションにライトモードの切り替え機能を追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の構成][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
