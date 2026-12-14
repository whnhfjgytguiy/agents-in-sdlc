---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "GitHub Copilot app で最初のエージェントセッションを開始し、ゲームカードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認してクイックチャットを使ったので、次は**エージェントセッション**を開始し、プロジェクトに最初の変更を加えます。変更は小さくします。ゲームデータには星評価がすでにありますが、ホームページのゲームカードには表示されていません。エージェントに表示させ、変更をレビューし、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- エージェントセッションを開始して、セッションの構造を学びます。
- エージェントに小規模で対象を絞った変更を依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲームカードに表示されるのはタイトル、カテゴリ、パブリッシャー、説明だけです。ウォームアップとして、各カードに既存の評価を表示させます。最初のセッションにぴったりな、小さく独立した変更です。

## セッションの構造

**セッション**は、専用の分離されたワークスペースで実行されるエージェントとの会話です。各セッションには専用の Git worktree とブランチが割り当てられます。これにより、あるセッションで機能を追加し、別のセッションでバグを修正するなど、変更を競合させずに複数のセッションを同時に実行できます。セッションはサイドバーにリポジトリごとにグループ化して表示されます。選択するとセッションを切り替えられます。

セッションには、エージェントとの**会話**、ファイルを調べて編集するエージェントの**ツール操作**、差分とともに表示される**変更ファイル**の 3 つがあります。

## セッションを開始して変更を依頼する

新しいセッションを開始し、プロジェクトの確認と機能の実装に取りかかります。[アプリをセットアップしたとき][prior-lesson]に、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用のセッションを作成して変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバー上部の **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト欄の下で、新しい working tree と **Interactive** モードを選択し、次のプロンプトを入力します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して Copilot にプロンプトを送信します。

Copilot app は、新しい worktree (プロジェクトの分離されたコピー) を作成してから作業を開始します。プロジェクトを調べ、必要なファイルを見つけて、新機能に必要なコードを作成します。Copilot app で新機能を追加できました。

## 差分をレビューする

AI が生成した変更は、小さなものであってもマージする前にレビューしてください。Copilot app で変更を確認します。

1. アプリの右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選択すると、変更ファイルとその差分が表示されます。

    ![Create PR ボタンの右にある Toggle review panel ボタンを矢印で示した、GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームカードを表示する中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` の場合は "No rating yet" に切り替える、次のような小さなブロックになるはずです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは決定論的ではなく確率的に動作するため、生成コードは例と異なる場合があります。ただし、比較的似たコードになるはずです。

## 変更を確認する

ブラウザーを開く前に、エージェントによる自動チェックの結果を確認します。数値の `starRating` と、`null` の場合の代替表示がテストされていることを確認してください。前提条件が不足していたり、チェックがスキップされていたりする場合は成功ではありません。インストールを求められた場合は、内容を確認してから承認します。

コードを読むだけで動作すると判断するのではなく、Copilot に Web サイトを起動させ、更新された UI を確認します。Copilot にサイトを起動させ、ブラウザーキャンバスで開きましょう。

> [!TIP]
> キャンバスは、Copilot app 内で使えるインタラクティブなウィジェットです。後のレッスンではカスタムキャンバスを確認して自分でも作成しますが、ここでは組み込みのブラウザーキャンバスを使います。

1. 次のプロンプトで、アプリを起動してブラウザーキャンバスにページを表示するよう依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 少しするとアプリが起動し、Copilot app 内にブラウザーウィンドウが開きます。
3. 評価済みのゲームカードに 5 点満点の評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトでこのセッションが起動した開発サーバーを停止するよう依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次は、コードベースに変更をマージするためのプルリクエスト (PR) を作成します。

1. 右上にある **Create PR** を選択します。
2. 求められたら **Sign in with your browser** を選択し、画面の指示に従って認証します。
3. リポジトリのポリシーにより PR 作成前に関連するイシューが必要だと Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビューペインで PR を開きます。ここで必要に応じてレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択して、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って、最初の変更をリリースできました。このレッスンでは、次のことを行いました。

- エージェントセッションを開始して、セッションの構造を学びました。
- ゲームカードに小さく対象を絞った変更を加えるよう、エージェントに依頼しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を開き、チェックをレビューして、明示的にマージしました。

次は[フィルタリングのイシューから始め、Plan と Autopilot モードを使って][next-lesson]大きな機能を作成します。

## リソース

- [GitHub Copilot app でエージェントセッションを使う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app でイシューとプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
