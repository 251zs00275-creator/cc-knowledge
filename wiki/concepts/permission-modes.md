---
type: concept
title: "パーミッションモード"
created: 2026-05-05
sources: 2
tags: [security, safety, workflow]
---

## 定義

Claude Codeがファイル編集・コマンド実行・ネットワークリクエストを行う際に「確認を求めるか自動実行するか」を制御するモード設定。セッション全体の「自律性と監視のバランス」を定める基本設定。`Shift+Tab`でセッション中にサイクル切り替え可能。

## ソース間の比較・統合

**[[sources/permission-modes]]**（公式ドキュメント）：

| モード | 自動承認範囲 | 用途 |
|---|---|---|
| `default` | 読み取りのみ | 開始時・機密作業 |
| `acceptEdits` | 読み取り＋ファイル編集＋一般的FSコマンド | コードの反復処理 |
| `plan` | 読み取りのみ（実装なし） | コード探索・変更前 |
| `auto` | 全て（分類器バックグラウンドチェック付き） | 長時間タスク |
| `dontAsk` | allowルール/読み取り専用のみ | CI・ロックダウン環境 |
| `bypassPermissions` | 全て（安全チェックなし） | 隔離コンテナ・VMのみ |

- auto modeの分類器：デフォルトブロック項目（curl|bash・機密データ送信・本番デプロイ・force push等）
- auto modeの要件：Max/Team/Enterprise/APIプラン + 特定モデル + Anthropic APIのみ
- フォールバック：3回連続または合計20回ブロックで一時停止
- 保護されたパス：`.git`・`.vscode`・`.idea`・`.husky`・`.claude`（一部除く）はbypassPermissions以外で自動承認不可

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- プロンプト疲労軽減の3方式：auto mode / ホワイトリスト / サンドボックス
- 10回目の承認後は「本当にレビューしていない、クリックしているだけ」の問題を認識している

## 未解決の問い・矛盾点

- auto modeはまだリサーチプレビュー。分類器の判断基準の詳細は公開されていない
- bypassPermissionsの適切な使用境界（「本当に隔離された環境」の定義）

## 関連

- [[concepts/agentic-loop]]
- [[concepts/plan-mode]]
