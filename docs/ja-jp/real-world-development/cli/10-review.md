---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローに取り組みました。このワークショップでは、次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトと登録済みのフィルタリングのイシューを確認しました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリングのイシューから始め、Plan モードで方針を定め、Autopilot モードで構築して、Interactive モードでレビューしました。
- カスタム指示でエージェントを案内し、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを試しました。
- 要件、テスト範囲、スキルの結果、ブラウザーの根拠を確認する QA カスタムエージェントを作成して選択しました。
- フィルタリングの変更全体をレビューし、Agent Merge による PR のマージを許可しました。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使うスラッシュコマンドを確認しました。

## リリースした内容

ワークショップでは、最新の `main` からそれぞれ作成したブランチで 2 つの PR を作成します。

1. **星評価**: 既存の `starRating` と未評価状態をゲームカードに表示します。
2. **フィルタリングと品質ワークフロー**: フィルタリングを実装し、指示を更新して機能に適用し、`quality-checks` のレポート形式をカスタマイズし、QA プロファイルと関連テストを追加します。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップの手順を簡潔にするため、すべての作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザーでの確認、MCP を通じた Copilot のブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はこれらの結果に要件とテスト範囲のレビューを加えました。

追加するテストは、実際に存在するテスト範囲の不足を解決する必要があります。QA の実行で新しいテストが不要と判断される場合もあります。マージを許可する前に、コードと根拠をレビューし、変更後は影響を受ける根拠を再確認してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の結果を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。会話をまたいでカスタマイズを再利用し、チームのニーズに合わせて調整しましょう。指示は標準を定め、スキルは繰り返し実行する作業を記述し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **モードとモデル** を選びます。構築前に方針を検討するときは **Plan**、小さな変更を随時確認しながら進めるときは **Interactive**、範囲が明確なタスクには **Autopilot** を使います。通常の編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

作業環境と同様にコンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、生成結果が大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI で試せる機能をいくつか紹介します。

- `/review` でコードレビューエージェントに変更を分析させます。
- `/rubber-duck` で問題を話し合い、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送ります。

## 次のステップ

ツールの使い方を上達させるには、使い続けるのが一番です。製品コード、趣味のコード、長い間作りたかった小さなアプリなどで活用しましょう。学んだことをチームと共有し、互いに学び合ってください。ドキュメントも引き続き確認しましょう。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。別の環境で学ぶ場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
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
