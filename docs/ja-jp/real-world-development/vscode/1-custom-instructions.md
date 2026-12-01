---
title: "演習 1 - Custom instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot に具体的なコンテキストを伝える方法はいくつかあります。中でも重要なのは、コード生成の指針を伝える [instruction file][instruction-files] です。

この演習では、次のことを行います。

- リポジトリの custom instructions とパス単位で適用される instruction file を通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- *現在の* instruction を使って、フィルタリングに必要な最初のデータスライス（publishers helper）を生成します。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する標準を追加します。
- 同じプロンプトを再実行し、生成コードに新しい標準が反映されることを確認します。
- instruction の更新とフィルタリングの最初のデータスライスを `main` に commit し、次の演習で Copilot が最新の指示を使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot の動作は確定的ではありません。この演習の目的は、instruction を更新した後の振る舞いの*傾向*を確認することであり、出力を 1 文字ずつ一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys には、優れた開発チームと同じように、開発プラクティスに関するガイドラインや要件があります。たとえば次のとおりです。

- データレイヤーには、必ず unit test が必要です。
- UI はダークモードにし、モダンな印象にする必要があります。
- コードのドキュメントは、TSDoc の doc comment として追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

Instruction file を使うと、ここに挙げたプラクティスに沿ってタスクを進めるために必要な情報を Copilot に渡せます。

### Custom instructions

Custom instructions を使うと、コンテキストや設定を Copilot に渡し、コーディングスタイルや要件を理解させられます。コーディング規約、使用するライブラリ、コードに含めるコメントの種類などを指定でき、提案やコードスニペットをより適切なものにできます。リポジトリ全体に適用する instruction と、特定のファイル種別に適用するタスクレベルのコンテキストを作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。使用する技術スタック、開発中のものの概要、ベストプラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語に関するガイドラインや、UI component の作成、unit test の追加など、特定の作業に関するガイダンスを提供します。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction file と、`applyTo` front matter が指定された `*.instructions.md` ファイルの両方を使います。
>
> Copilot は [AGENTS.md や CLAUDE.md など、別の標準に基づく instruction file][custom-instructions-support]にも対応しています。

### Instruction file を管理するためのベストプラクティス

Instruction file の作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプルプロジェクトの例は代表的なアプローチを示しています。基本的には次のようにします。

- `copilot-instructions.md` には、開発中のものの説明、プロジェクト構成、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` は、unit test、Astro component、データレイヤーなどのファイル種別や、特定のタスクに関する具体的な指示に使います。
- 自然言語で明確に説明します。望ましいコードと望ましくないコードの例を示します。

Instruction file の作り方にも、AI の使い方にも、唯一の正解はありません。試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file のセットを用意しましょう。このプロジェクトでは、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルを確認できます。
>
> Copilot に instruction file を作成させることもできます。各 surface での操作は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など）。必要な場合は、利用中の surface に関するレッスンで説明します。
>
> テンプレートや出発点を探している場合は、instruction file、custom agent、その他のリソースを集めた [awesome-copilot][awesome-copilot] リポジトリを参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instructions を確認する

このリポジトリに含まれる instruction file を確認しましょう。中心となる `copilot-instructions.md` が 1 つあり、さまざまなタスク向けの `*.instructions.md` ファイルもあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらの指示は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、test などに関する instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。冒頭の `applyTo` フィールドには、適用対象を決める glob パターン（リポジトリのルートからの相対パス）が設定されています。この例では、`**/*.test.ts` に一致するファイルなど、すべての TypeScript test ファイルが対象です。
5. このプロジェクトの unit test 作成に特化した指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の既存ファイルへのリンクがあります。このように大きな instruction のセットを、小さく再利用しやすいファイルに分けたり、コード生成時に Copilot が参考にできる例を示したりできます。（ここに記載されたパスは、リポジトリのルートではなく instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment とファイルコメントヘッダーに関するルールを追加します。

## 変更用のブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。必要な手順で説明します。

Custom instructions の効果を確認するため、まず現在の instruction file を使ってプロンプトを送信します。その後、instruction を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で開いたエディタータブをすべて閉じ、Copilot に必要なコンテキストだけが渡るようにします。
2. helper の配置先を Copilot に知らせるため、`src/lib/publishers.ts` を開きます。
3. Chat ビューの agent dropdown で **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べてコードを更新します。helper ファイルと test など、複数のファイルが変更されることがあります。
6. 提案された helper が型付き関数であり、最初の引数として `db` client を受け取り、publisher の型付き配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約によるものです。
7. 提案されたコードに、TSDoc doc comment とファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。重要なのは、instruction 更新後に一貫性が向上するかを確認することです。

## リポジトリ全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するファイルです。コーディング標準を記載して、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準は記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準の直後に、次の Markdown 行を追加し、ファイルコメントヘッダーと TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file はリポジトリレベル（`.github/copilot-instructions.md`）で全体的なガイダンスを記載することも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` として作成することもできます。今回追加した doc comment のルールのように、プロジェクト全体の標準を記載するには、リポジトリレベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をリセットします。
2. `src/lib/publishers.ts` をクリックし、Copilot が対象ファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc comment が含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準を適用させ、次の演習で利用する実際のコードに反映できました。

## Instruction を commit してブランチを push する

Instruction file もリポジトリ内の他のファイルと同じように、ソース管理で管理します。変更を commit してブランチをリポジトリに push しましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、instruction と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. ターミナルで次のコマンドを実行し、instruction の更新と helper の土台に対して Copilot が変更したすべてのファイルを stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルからブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したら、バックログにあるドキュメント標準の issue に関連付けてプルリクエストを作成します。手動で作成することもできますが、プロジェクトに接続済みの GitHub ツールを使って Copilot に依頼できます。issue を探し、issue をクローズするプルリクエストを作成し、マージするよう依頼します。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、これが最初の演習です。プロジェクトテンプレートでは GitHub のツールが workspace に接続済みなので、追加のセットアップは不要です。Copilot がツールを初めて使うときに、VS Code から GitHub へのサインインを求められる場合があります。表示される手順に従ってください。Model Context Protocol (MCP) によるこの接続の仕組みは、後の演習で学びます。

1. codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には instruction の更新と、今後のフィルタリング作業に向けた publishers helper の土台の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. Copilot が GitHub の操作を実行する許可を求めたら、コマンドを確認して、適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージを依頼し、ブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作やシェルコマンドの実行許可を求めたら、コマンドを確認し、適切な場合に **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- *既存の* instruction を使ってコード生成プロンプトを送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、提案コードに新しい標準が適用されることを確認しました。
- 次の演習で作業を続けられるよう、instruction の更新と helper の土台を `main` に commit しました。

次は [agent mode][next-lesson] で instruction を使い、Copilot にコードベース全体にわたる新機能を追加させます。

## リソース

- [GitHub Copilot の custom instructions 用 instruction file][instruction-files]
- [Custom instructions を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けの custom instructions を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instructions][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
