---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織では、解決されていないセキュリティ上の問題、更新が必要なレガシーコード、実装する時間がなくバックログに残り続ける機能要望など、技術的負債に直面しています。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に行います。エージェントの作業が完了すると、人間がレビューできるドラフト PR を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

Copilot cloud agent で次のことを確認します。

- コード生成の環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定めたイシューの重要性を理解する。
- イシューを Copilot に割り当てる。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを開発したコントラクターは、ドキュメントをほとんど残しませんでした。まず、アプリケーションのエクスポートされた関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに同じカテゴリの別のゲームを表示すれば、ユーザーは引き続きゲームを探せます。今のところ、受け入れテストで UX を試せる程度の実装でかまいません。優先度の高いイシューがほかにあるため、これは現在ブロックされています。

これらは優先順位が下がりやすいタスクであり、Copilot cloud agent に適しています。Copilot cloud agent が非同期に作業している間、開発者は別の作業を進め、後から戻って成果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば、[GitHub イシューを Copilot に割り当てる][assign-issue]方法があります。割り当てると Copilot は進捗を管理するドラフトプルリクエストを作成し、環境を準備してタスクに取りかかります。実行中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作にも、詳細を調べると複雑な部分があります。[Copilot cloud agent のタスク範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に作業し、学び、試し、改善します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示とその役割を学びました。すでにカスタム指示の演習を完了していれば、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、cloud agent の効果を後で確認できるよう、作業を割り当てる前にリポジトリに含まれる指示ファイルを読み取り専用で確認します。

GitHub の Web UI または起動中の Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで **Code lacks documentation** イシューを cloud agent に割り当てたら、生成されたプルリクエストに TSDoc コメント、TypeScript の規約、ファイルヘッダーが反映されていることを確認します。後続の演習で PR をレビューするときにも、これらの指示を確認します。

## Copilot cloud agent の開発環境を設定する

コードの作成には、通常、必要な開発ツールと依存関係を整える環境やセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同様です。Copilot は SWE と同じように作業します。

Cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に[セットアップワークフロー][setup-workflow]を作成すると、作業を始める前に必要な開発ツールや依存関係を準備できます。このラボのため、必要な設定はあらかじめ用意されています。Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、単一 Astro アプリ用にマイグレーションとシードが済んだ SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順* に必要な最小限の権限を設定します。Copilot は自身の操作に専用のトークンを使用します。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。手順でクローンしない場合は、完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL になっています)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストに必要なデータを用意するため、ローカルの SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフローと同様の形式ですが、次の点を確認してください。

- `copilot-setup-steps` という 1 つのジョブがあり、Copilot が PR 作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあるため、Copilot の実行を待たずにリポジトリの **Actions** タブから手動でワークフローを実行できます。セットアップが正しく動作するか試すときに便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり不足していたりするプロジェクトは少なくありません。こうした技術的負債を放置すると、生産性が低下し、コードベースの保守や新しいメンバーの受け入れが難しくなります。Copilot はドキュメント作成が得意なため、cloud agent に依頼するのに適したタスクです。バックグラウンドで必要なドキュメントを作成させ、後の演習で成果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しいイシューのダイアログを開きます。
4. **Blank issue** を選択してイシューを作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択してイシューを作成します。
8. 右側で **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![イシューに Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に新しい PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成していることを確認します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかることがあります。Copilot は環境を作成し (前述のワークフローを実行)、プロジェクトを分析して、問題に取り組む方法を決めています。

13. リストと、実行する予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot がイシューの作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ウィンドウを更新する必要がある場合があります。

16. ライブセッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、計画を立て、コードを作成するまでの動きを確認できます。

数分かかる場合があります。Copilot cloud agent の主な利点は、タスクを非同期に実行し、その間に別の作業を進められることです。この機能を使い、もう 1 つのタスクを割り当ててから、アプリの機能を追加するコードを書きます。

## ゲーム詳細ページに関連ゲームを追加する

デザインチームが希望する関連ゲームの表示は、それほど時間がかからない作業かもしれません。それでも、Copilot cloud agent に任せれば、別の作業に時間を使えます。cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しいイシューのダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択してイシューを作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![イシューに Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

間もなく、Copilot が作業中であることを示す 👀 がイシューの最初のコメントに表示されます。

![イシューに取り組んでいることを示すため、Copilot が目の絵文字を使っているスクリーンショット](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。cloud agent は SWE と同様に作業するため、常時監視する必要はなく、完了後にレビューできます。次は、カスタムエージェントの作成と使い方を確認します。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent にイシューを割り当てると、非同期に作業させることができます。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などを依頼できます。

このレッスンでは、次の内容を確認しました。

- コード生成環境をカスタマイズする
- 操作を安全に行う
- 範囲を明確に定めたイシューの重要性を理解する
- イシューを Copilot に割り当てる

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub イシューを Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
