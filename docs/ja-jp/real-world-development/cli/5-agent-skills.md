---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、フィルタリングを検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードの動作を確認し、instruction file を使って標準に従うよう Copilot を導きました。test や lint、継続的インテグレーション (CI) の他の作業はどうでしょうか。

こうした作業には **agent skill** が適しています。skill を使うと、Copilot にこのような操作の実行方法を伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 実行結果の形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys は unit test、lint、type check に `quality-checks` skill を使っています。チームでは結果を読みやすくするため、レポートを改善したいと考えています。

## Instruction、script、resource

Agent skill には、再利用可能なタスクの指示、実行可能な script、補助 resource が含まれます。agent は必要に応じて読み込みます。基本的には、skill 名と同じ名前のフォルダーと、その中にある `SKILL.md` で構成されます。Markdown には、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すべき状況に関するガイダンスが含まれます。フォルダーには、skill が使う script やその他の resource を格納するサブフォルダーも置けます。

> [!NOTE]
> skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

skill はプロジェクトの `.github/skills` に配置してチームで共有・再利用したり、ユーザーの skill フォルダー `~/.copilot/skills` に配置したりできます。

## Skill を確認する

Tailspin Toys チームが unit test、lint、type check の実行に使う `quality-checks` skill を見ていきましょう。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を読みます。説明は Copilot が skill を呼び出すタイミングを判断するのに役立ちます。
3. 指示を読み、Copilot が test と lint を実行する方法を確認します。
4. skill にはまだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接 skill を呼び出すことも、自然言語で指示することもできます。3 種類のチェックを実行するよう Copilot に依頼します。

1. Interactive mode のフィルタリング会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に出力されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功の有無、tool が報告した内容がわかる、より良いレポートにしましょう。skill を更新して、その形式を指定します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更を加えたので動作を確認します。Copilot CLI は会話を再起動せずに、編集済みの skill を再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使用しました。このレッスンでは、次のことを行いました。

- unit test、lint、type check 向けの `quality-checks` skill を確認しました。
- 結果の形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィーチャー PR に含まれます。次は [Playwright MCP サーバー][next-lesson]を使って、Copilot がサイトを直接操作できるようにします。

## Skill の例をさらに確認する

以下はコミュニティでの実例であり、追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [ブラウザーのテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
