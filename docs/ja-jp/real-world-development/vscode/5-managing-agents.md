---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agents][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、コードベースを調べ、変更を提案し、ファイルを編集してコマンドを実行するなど、自律的に作業します。作業は自分のマシン上でリアルタイムに進むため、VS Code の Copilot Chat では tool の呼び出しやファイルの編集を逐一確認できます。差分をインラインでレビューし、個々の変更を承認または取り消し、エディターを離れずに追加プロンプトを送って作業を調整・拡張できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視します。
- 提案されたファイル編集をレビューして承認します。
- セッションの途中で agent に指示を追加し、ハイコントラストに加えてライトモードの切り替えを依頼します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ用 custom agent は、ハイコントラストモードを実装しています。作業中、デザインチームから新たな依頼がありました。既定のテーマが暗すぎると感じるユーザー向けに、ライトモードへの切り替えも追加してほしいとのことです。新しい会話を最初から始めるのではなく、既存のセッションに指示を追加して作業を広げます。

## Copilot の進捗を監視する

Copilot Chat ビューには、agent が実行する各手順が表示されます。調査したファイル、実行したコマンド、提案した編集を確認できます。各ファイルの編集は差分と **Keep** / **Undo** の操作とともに、チャット内に表示されます。

1. 演習 4 で使った Copilot Chat ビューに戻ります。
2. agent の作業中にチャットをスクロールし、各 tool の呼び出しを確認します。ファイルの読み取り・編集や、実行を求めるターミナルコマンドが表示されます。
3. agent がファイル編集を提案すると、差分がチャット内に表示されます。
   - **Keep** を選択すると変更を承認します。
   - **Undo** を選択すると変更を取り消し、agent に再度作業させます。
4. チャット上部の **Files changed** を開くと、このセッションで agent が変更したファイル全体を確認できます。

> [!NOTE]
> ターミナルコマンドの実行など、tool の許可を求められることがあります。その場合、agent は一時停止して **Allow** を表示します。内容を確認し、許可してもよいコマンドだけを承認してください。

5. agent がハイコントラストモードの実装を完了するまで待ちます。変更内容をまとめた最終メッセージが表示されます。

## Agent にライトモードを追加するよう指示する

ハイコントラストモードができたら、同じ会話でライトモードへの切り替えも依頼します。同じチャットセッションを続けるため、agent は先ほどの作業で変更した component、スタイルの方針、local storage のパターンなど、すべてのコンテキストを保持しています。

1. Copilot Chat の入力欄に、次のフォローアッププロンプトを送信します。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent はすでに行った変更を確認して、ライトモードの追加を提案します。
3. ハイコントラストモードと同じように、新しい編集を確認します。各差分で **Keep** または **Undo** を選択します。
4. たとえば toggle UI を意図しない形でリファクタリングするなど、agent の方向性が希望と異なる場合は、チャット入力欄の隣にある **Stop** ボタンで停止し、補足のメッセージを送信します。

> [!TIP]
> 進行中のセッションに指示を追加すると、最初からやり直すよりも短時間で作業を調整できます。追加プロンプトで変更を依頼できます（「CSS を簡潔にして、selector の重複ではなく CSS variable を使う」など）。方向性を修正したり（「3 つ目の toggle は追加せず、既存の設定パネルにライトモードを統合する」など）、範囲を広げたり（「両方の toggle にキーボードショートカットも追加する」など）できます。

## 作業内容をレビューする

commit する前に、agent が変更したファイルを確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更されたファイルの一覧を確認します。Astro component、スタイル、関連 test などが更新されているはずです。
3. 変更ファイルをいくつか開き、差分を確認します。custom agent のアクセシビリティパターン（ARIA 属性、キーボード操作、セマンティック HTML、local storage による保存）が反映されていることを確認します。
4. 問題がなければ **Source Control** パネルから変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat の agent mode を使い、進行中のセッションを監視して調整しました。ファイル編集を確認し、変更を承認または取り消し、コンテキストを失わずに作業を拡張するフォローアッププロンプトを送信しました。

このレッスンでは、次のことを確認しました。

- agent の作業をリアルタイムで監視する
- 個々のファイル編集を承認または取り消す
- 作業中のセッションにフォローアップの指示を送る

[次のレッスン][next-lesson]では、アクセシビリティの変更をプルリクエストとして公開し、このラボを通じてローカル custom agent が作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
