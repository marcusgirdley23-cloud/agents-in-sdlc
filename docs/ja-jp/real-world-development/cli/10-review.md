---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys で一連の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されたフィルタリングの issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング issue から始め、Plan mode で進め方を決め、Autopilot mode で実装し、Interactive mode でレビューしました。
- custom instructions で agent を導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 要件、テストカバレッジ、skill の結果、ブラウザーの根拠を評価する quality assurance (QA) custom agent を作成して選択しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR に対して Agent Merge を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使える slash command を確認しました。

## リリースした内容

このワークショップには、それぞれ更新済みの `main` から作成した別々のブランチに、2 つの PR の節目があります。

1. **星評価:** 既存の `starRating` と未評価の状態をゲームカードに表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連する test を追加します。

フィルタリングの計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動 test、ブラウザーでの手動確認、MCP による Copilot のブラウザー操作など、いくつかの方法でコードを確認しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で報告しました。QA はこれらの結果に要件とテストカバレッジの確認を加え、PR 作成前の判断を支援しました。

追加する test は、実際に不足しているケースを補うものであるべきです。QA の実行で新しい test が不要と判断される場合もあります。マージを許可する前に、コードと根拠をレビューしてください。変更があった場合は、影響する検証結果を更新します。

## ベストプラクティス

Copilot に与えるコンテキストと tool は、その作業に影響します。このワークショップでは instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。会話をまたいでこれらのカスタマイズを再利用し、チームのニーズに合わせて調整しましょう。Instruction は標準を設定し、skill は繰り返し実行する作業を記述し、custom agent は専門家の役割を定義し、MCP サーバーは外部 tool と接続します。agent の要約だけでなく、実際の変更と tool の結果をレビューしてください。

タスクに合わせて**モードとモデル**を選びます。**Plan** は実装前の検討、**Interactive** は変更を確認しながら進める作業、**Autopilot** は範囲の明確なタスクに適しています。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を作るのか、なぜ必要か、どのように作るかを明確に伝えると、出力が大きく変わります。

## さらに確認する

主要なワークフローは完了しました。Copilot CLI には、次のような機能もあります。

- `/review` で code review agent に変更の分析を依頼します。
- `/rubber-duck` で問題を整理し、別の視点から検討します。
- `/fleet` で独立したサブタスクを並行して実行します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールでも、上達する一番の方法は使い続けることです。本番コード、趣味のコード、何年も作ろうと思いながら手を付けていなかったアプリなどで試してみましょう。チームで学んだことを共有し、他の人の経験からも学びます。そして、ドキュメントを読んで機能を探してください。

ターミナルから Tailspin Toys を発展させたい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。異なる環境での作業を比べるには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
