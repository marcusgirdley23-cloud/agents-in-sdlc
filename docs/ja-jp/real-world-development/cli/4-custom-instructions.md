---
title: "レッスン 4 - Custom instructions で Copilot に指示する"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合、そのガイダンスを Copilot が参照できるようにします。[Instruction file][instruction-files]には、どのコードが必要かだけでなく、どのように構成するかも記述できます。フィルタリング機能を実装したので、Copilot が参照した instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位で適用される instruction file が agent にどのように伝わるかを確認します。
- コーディング標準に従うよう instruction file を更新します。
- instruction file がコードに及ぼす影響を確認します。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインや要件があります。たとえば次のとおりです。

- コメントにはコードの内容を繰り返すのではなく、意図や自明でない判断を記述します。
- `db/` と `src/lib/` の export された関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記載します。`db` 引数を注入する場合は、その説明も含めます。
- 再利用可能な Astro component には `Props` の契約を説明し、関連するコードの変更時にはコメントを最新の状態に保ちます。
- 既存の書式設定と lint のガイダンスを維持します。

Instruction file を使うと、ここに挙げたプラクティスに沿ってタスクを進めるために必要な情報を Copilot に渡せます。

## Instruction file

Custom instructions を使うと、コンテキストや設定を Copilot に渡し、コーディングスタイルや要件を理解させられます。コーディング規約、使用するライブラリ、コードに含めるコメントの種類などを指定でき、提案やコードスニペットをより適切なものにできます。リポジトリ全体に適用する instruction と、特定のファイル種別やタスクに関する instruction を作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに関するガイドラインを提供します。

> [!NOTE]
> その他の instruction 形式や対応状況は環境によって異なります。特定の形式を前提にする前に、[custom instructions の対応状況に関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトの custom instructions を確認する

スターターのプロジェクトには、すぐ使えるようにいくつかの instruction file が含まれています。変更を加える前に現在の内容を確認し、変更後の効果と比較しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディングガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、test などの instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。冒頭の `applyTo` フィールドには、適用対象を決める glob パターンが設定されています。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction file や既存のプロジェクトファイルへのリンクを確認します。大きな instruction を小さく再利用しやすいファイルに分け、Copilot が参考にできる例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存のファイルはよい出発点ですが、まだ不足があります。中心となる `copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントを追加するよう指示します。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** というセクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。instruction を保存した後、Copilot CLI を終了してフィルタリングの会話を再開します。これにより、機能のコンテキストを保ったまま新しいガイダンスを読み込めます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリルートで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められたら、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に次のプロンプトを送り、更新したガイダンスを適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。追加された TSDoc コメントを確認し、コードの内容を正確に説明していることを確かめます。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを取得する方法を確認し、新しい標準を機能に適用しました。次のことを行いました。

- リポジトリの instruction とパス単位で適用される instruction file が agent にどのように伝わるかを確認しました。
- コーディング標準に従うよう instruction file を更新しました。
- instruction file がコードに及ぼす影響を確認しました。

次は、再利用可能な `quality-checks` skill を[カスタマイズして実行][next-lesson]し、lint と test を一貫して実行します。

## リソース

- [Copilot CLI に custom instructions を追加する][instruction-files]
- [Custom instructions の対応状況][custom-instructions-support]
- [Custom instructions を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
