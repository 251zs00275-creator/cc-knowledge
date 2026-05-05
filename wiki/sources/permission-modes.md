---
type: source
title: "パーミッションモードを選択する"
created: 2026-05-05
lang: ja
tags: [permissions, security, official-docs]
original: "raw/パーミッションモードを選択する.md"
---

## 要約

Anthropic公式ドキュメント。Claude Codeのパーミッションモード（default・acceptEdits・plan・auto・dontAsk・bypassPermissions）の仕様と使い分けを解説。各モードでの自動承認範囲・切り替え方法・保護されたパスのルールを詳述。特にauto modeはリサーチプレビューで、別の分類器モデルがアクション実行前にレビューする仕組みを持つ。

## 主要なポイント

- **モード一覧**：
  - `default`：読み取りのみ自動承認。開始時・機密作業向け
  - `acceptEdits`：読み取り＋ファイル編集＋一般的なファイルシステムコマンド自動承認
  - `plan`：読み取りのみ。実装前の探索・計画向け
  - `auto`：全アクションを分類器がバックグラウンドでレビュー。Max/Team/Enterprise/API限定
  - `dontAsk`：allow/read-onlyルール以外を自動拒否。CI向け
  - `bypassPermissions`：全チェックスキップ。コンテナ・VM限定
- **auto modeの分類器**：デフォルトでcurl|bash・機密データ送信・本番デプロイ・force pushをブロック。会話中に述べた境界もブロック信号として機能
- **auto modeのフォールバック**：分類器が3回連続または合計20回ブロックすると一時停止
- **保護されたパス**：`.git`・`.vscode`・`.idea`・`.husky`・`.claude`（一部除く）はbypassPermissions以外で自動承認されない
- **切り替え**：`Shift+Tab`でdefault→acceptEdits→planをサイクル。起動時は`--permission-mode <mode>`

## 引用・データ

- auto modeの要件：Max/Team/Enterprise/APIプラン + Sonnet 4.6/Opus 4.6/Opus 4.7 + Anthropic APIのみ（Bedrock/Vertex/Foundry不可）

## 関連ページ

- [[concepts/permission-modes]]
- [[concepts/plan-mode]]
- [[concepts/agentic-loop]]
