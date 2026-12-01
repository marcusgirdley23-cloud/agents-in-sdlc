---
title: "演習 3 - Custom agents"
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

Custom agent について、次のことを確認します。

- custom agent の定義方法
- custom agent にタスクを割り当てる方法

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにしたいと考えています。最近のユーザーフィードバックでは、テキストと背景色のコントラストが不十分なため、現在のダークテーマが読みにくいという意見がありました。このアクセシビリティの課題に対応するため、デザインチームはユーザーが切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なので、できるだけ早く実装したいと考えています。custom agent を使って機能を生成します。

## アクセシビリティ用 custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのように導くか確認しましょう。

codespace に戻り、アクセシビリティ用 custom agent のファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の項目を確認します。
   - アクセシブルな Web サイトのコード生成を担当する際の基本事項
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある問題や間違い

## issue を作成して割り当てる

Mission control は、環境内のすべての agent を管理する場所です。Copilot cloud agent にタスクを割り当てたり、進行中の作業を監視したり、指示を追加してエージェントの作業を調整したりできます。まず、ハイコントラストモードの作成を Copilot に依頼しましょう。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てのダイアログを開きます。
9. 一覧から **Accessibility agent** を選択します。

    ![custom agent と Accessibility が選択された cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を始めます。

## まとめと次のステップ

特定のタスクや分野に合わせた AI アシスタントである、GitHub Copilot の [custom agent][custom-agents]について学びました。custom agent を使えば、チームの知識や標準を再利用できる形でまとめ、Copilot が作業をより効果的に進めるための指針にできます。

次のことを確認しました。

- custom agent の定義方法
- custom agent にタスクを割り当てる方法

Copilot がハイコントラストモードを実装している間に、[mission control から agent セッションを監視して誘導][next-lesson]しましょう。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使うための準備][org-custom-agents]
- [Enterprise で custom agent を使うための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
