---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップアプリケーションです。GitHub Copilot CLI を基盤として GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分ですべての作業を行うのではなく、それぞれ独立したワークスペースで複数のエージェントを並行して指示し、繰り返し作業を自動化するワークフロー向けに設計されています。Node.js のインストールとプロジェクトの準備ができたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートによって用意されたバックログなど、ワークスペースを確認します。
- クイックチャットを試して、アプリについて質問します。

## シナリオ

チームは、増え続けるバックログに対応するために AI エージェントを導入しています。Copilot app では、イシューの選択、エージェントの実行、変更のレビュー、プルリクエストのマージを一か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用してください。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずアプリをインストールします。Windows、macOS、Linux 向けのバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリをアプリに追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディングページ][download-app]を開きます。
2. 使用中のプラットフォーム向けのアプリをダウンロードし、ランディングページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、画面の指示に従って GitHub.com または GHE.com のアカウントでサインインします。データ所在地に対応する GitHub Enterprise Cloud を利用している場合は **GitHub Enterprise Cloud** を選択し、プロンプトが表示されたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を利用している場合は、まずクラウドアカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインインガイド][ghes-sign-in]に従って、ブラウザーでアプリを認証します。

5. オンボーディングでリポジトリを選択するよう求められた場合は、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリの選択をスキップして、オンボーディング後に追加することもできます。
6. テーマを選択するよう求められたら選択して、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリが表示されていることを確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリが未接続の場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた所有者名とリポジトリ名を使います。
9. リポジトリがサイドバーに表示されていることを確認します。このレイアウトでは、`tailspin-toys` などのリポジトリフォルダーが **Sessions** の下にまとまり、その下に個々のセッションが表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーには次の領域があります。

- **New** — Copilot との新しいチャットセッションを開始します。
- **Pull requests** — アプリの GitHub ネイティブ統合を通じてプルリクエストを表示します。アプリを離れずに、PR を閲覧、絞り込み、CI の状態確認、レビューできます。
- **Issues** — イシューを閲覧、絞り込み、イシューからセッションを開始できます。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みのエージェントタスクです。To-do リストの管理、定期的な保守など、手間のかかる作業を任せるのに役立ちます。振り返りでは次のステップとして紹介します。別のワークショップ演習ではありません。
- **Customize** — MCP サーバー、プラグイン、スキルなどのコンポーネントを追加して、Copilot app の機能を拡張します。Playwright MCP の設定で使います。
- **Chats** — 独自のブランチやワークスペースが不要な質問やブレインストーミングのための軽量な会話です。最初のチャットを始めると表示されます。表示されていない場合は、**Sessions** の横にある **+** を選択してチャットを開始します。
- **Sessions** — リポジトリのフォルダーとそのエージェントセッションをまとめます。リポジトリ名 (`tailspin-toys` など) を選択してリポジトリビューを開くか、その下にあるセッションを選択して会話に戻ります。セッションはそれぞれ独立したワークスペースで実行されるため、変更を競合させずに複数のセッションを動かせます。星評価を追加するレッスンで、最初のセッションを開始します。

ワークショップを進めながら、ワークスペースを詳しく確認します。

> [!TIP]
> 困ったら Copilot に質問してください。操作方法が分からない場合や、何かが可能か知りたい場合は、Copilot が案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどなく、Tailspin Toys も例外ではありません。テンプレートから作成されたバックログを確認しましょう。

1. サイドバーの **Sessions** で Tailspin Toys リポジトリのフォルダー (その下にある個別のセッションではありません) を選択し、リポジトリ上部のナビゲーションで **Issues** を選択します。
2. イシュー番号ではなく、次のタイトルを使ってイシューを見つけます。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. イシューを選択して詳細を読みます。各イシューからエージェントセッションを開始できます。小さな最初の変更が終わったら、フィルタリングのイシューから作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。ほかのリポジトリの作業項目を確認する場合は、そのリポジトリをアプリに追加します。

## クイックチャットを試す

アプリの使い方に慣れるには、アプリ自体について質問してみましょう。**クイックチャット**を使うと、ブランチや worktree を作成せずに質問やブレインストーミングができます。セッションを開始せずに、その場限りの質問をするのに最適です。

1. サイドバーで **Chats** の横にある **+** を選択して、新しいチャットを開きます。**Chats** がまだ表示されない場合は、**Sessions** の横の **+** を選択して最初のチャットを開始します。チャットの後に **Chats** が表示されます。
2. セッションの仕組みについてアプリに質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションが独立した Git worktree で実行されるため、変更を競合させずに複数のエージェントを並行して実行できることが分かります。会話はいつでも続けたり、新しいチャットを開始したりできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、ワークスペースを確認しました。次のことを学びました。

- アプリをインストールし、GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- ワークスペースを確認し、**Issues** から用意されたバックログを見つける。
- クイックチャットで、その場限りの質問をする。

次は[最初のエージェントセッションを開始し][next-lesson]、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app でエージェントセッションを使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
