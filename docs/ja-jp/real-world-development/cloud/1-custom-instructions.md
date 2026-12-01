---
title: "演習 1 - Custom instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにしておきます。[Instruction file][instruction-files]を使うと、何をしてほしいかだけでなく、どのように進めてほしいかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instructions とパス単位で適用される instruction file を通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub issue を使って非同期に動作するため、その影響をリアルタイムで並べて示すのは難しいからです。このハーネスの後半で、cloud agent が作成したプルリクエストをレビューするときに、instruction file の効果を確認できます。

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

## リポジトリ全体に適用する標準を追加する

ここで編集するのは、コード内のドキュメントを TSDoc の doc comment とファイルレベルのコメントヘッダーとして記載するという、プロジェクト全体のルールです。cloud agent は、このハーネスの後半で割り当てる issue に取り組むときに、このルールを読み取ります。

編集の前に、作業用ブランチを作成します。cloud agent は issue の対象ブランチにある instruction を読み取りますが、ここでは変更をきちんと commit します。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## Instruction の更新を commit、push、マージする

Cloud agent は、issue が対象とするブランチの instruction file を読み取ります。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。したがって、cloud agent が新しい instruction を読み取れるよう、変更を `main` に反映する必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で Copilot に issue を割り当てるとき、cloud agent はこの instruction を読み取ります。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略して、`main` に直接 commit できます。ここでは実際のプロジェクトと同じ流れになるよう、ブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの後半で、cloud agent が作成するプルリクエストをレビューするときに、この標準が適用されていることを確認できます。

次は、[Copilot cloud agent に最初の issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の custom instructions 用 instruction file][instruction-files]
- [Custom instructions を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けの custom instructions を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
