---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合や、Copilot に背景情報を伝えたい場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、コード生成に関するガイダンスを提供し、Copilot に何をどのように実行してほしいかを伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム指示とパスに限定した指示ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期で動作するため、影響をリアルタイムで並べて示すのは困難です。後の演習で cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys のような開発チームには、開発方法に関するガイドラインと要件があります。たとえば、次のようなものです。

- データ レイヤーには、必ず単体テストを用意する。
- UI はダーク モードで、現代的な見た目にする。
- TSDoc のドキュメント コメントをコードに追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加する。

指示ファイルを使って、強調したプラクティスに沿ってタスクを実行できるよう、Copilot に適切な情報を提供します。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコード スニペットを得られます。リポジトリ全体に適用する指示も、特定の種類のファイルだけに適用する指示も作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに関する**すべて**のリクエストで Copilot に送信される単一の指示ファイルです。技術スタック、開発するものの概要、ベスト プラクティス、全体的なガイダンスなど、Copilot への多くのチャットや CLI リクエストに関係するプロジェクト情報を記述します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイルの種類を対象とする指示ファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの作成などのタスクに関するガイドラインを記述できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にだけ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成について詳しく説明することは、このワークショップの範囲外です。サンプル プロジェクトには、代表的な方法を示す例が含まれています。基本的には、次の点を意識します。

- `copilot-instructions.md` には、構築するものの説明、プロジェクトの構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記述します。
- `*.instructions.md` ファイルには、特定のファイル形式 (単体テスト、Astro コンポーネント、データ レイヤーなど) やタスクに関する指示を記述します。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示します。

指示ファイルの作成方法も、AI の使い方と同様に 1 つではありません。実際に試しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意することをお勧めします。このプロジェクトでは、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルを確認できます。
>
> Copilot に指示ファイルを作成してもらうこともできます。各環境での方法は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。必要な場合は、利用中の環境に対応したレッスンで説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを確認します。コアの `copilot-instructions.md` が 1 つあり、さまざまなタスク向けの `*.instructions.md` ファイルが複数あります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** の指針も確認してください。これらは、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データ レイヤー、テストなどに関する指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドは、リポジトリのルートからの glob で適用対象を指定します。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルに適用されます。
5. このプロジェクトの単体テストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。他の指示ファイル (`unit-tests.instructions.md` など) や既存ファイルへのリンクを確認します。これにより大きな指示を再利用可能な小さなファイルに分け、コード生成の参考例にリンクできます (パスはリポジトリのルートではなく、指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc コメントとファイル コメントのヘッダーに関するルールを追加します。

## リポジトリ標準を追加する

次に行う編集は 1 つだけです。コード内のドキュメントを TSDoc コメントとファイル レベルのコメント ヘッダーとして記述する、プロジェクト全体のルールを追加します。後の演習で Issue を割り当てると、cloud agent がこのルールを読み取ります。

編集の前に、作業用のブランチを作成します。cloud agent は Issue の対象ブランチから指示を読み取りますが、変更を整理してコミットするためにブランチを使います。

1. Codespace のターミナルで新しいブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。コードの提案を改善するために、リポジトリのコーディング標準を記述しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。既存のコーディング標準は記載されていますが、コード内のドキュメントに関するルールがないため、生成されたヘルパーにドキュメント コメントがありません。
3. 既存の標準のすぐ下に次の Markdown を追加します。ファイル コメントのヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、リポジトリ レベルの `.github/copilot-instructions.md` には全体的なガイダンスを、`*.instructions.md` ファイルには特定の言語、ファイル形式、タスクの指示を記述できます。追加したドキュメント コメントのルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

Cloud agent は、Issue の対象ブランチにある指示ファイルを読み取ります。次の演習で Copilot に Issue を割り当てると、`main` からブランチを作成します。cloud agent が指示を読み取れるよう、変更を `main` にマージする必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で Issue を割り当てると、cloud agent がこの指示を読み取ります。

> [!TIP]
> ワークショップで `main` に直接作業する場合は、ブランチを省略して `main` にコミットしてもかまいません。実際のプロジェクトでの手順に近づけるために、ここではブランチを使います。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。残りのハーネスで cloud agent が作成するプルリクエストをレビューするときに、この標準が適用されているか確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [効果的なカスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
