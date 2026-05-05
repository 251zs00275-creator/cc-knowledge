---
type: source
title: "一般的なワークフロー"
created: 2026-05-05
lang: ja
tags: [workflow, official-docs]
original: "raw/一般的なワークフロー.md"
---

## 要約

Anthropic公式ドキュメント。コードベース探索・バグ修正・リファクタリング・テスト・PR作成・セッション管理・Git worktreeによる並列セッション・拡張思考・ノート/非コードフォルダでの作業・CI統合など、日常的な開発タスクのステップバイステップガイド。各セクションにプロンプト例と実用的なヒントを含む。

## 主要なポイント

- **Plan Mode**：`Shift+Tab`または`--permission-mode plan`で起動。マルチステップ実装・コード探索・インタラクティブ開発に最適。計画承認後は auto/acceptEdits/手動の3オプション
- **Git worktree**：`claude --worktree <name>`で分離ディレクトリを作成し、複数タスクの並列Claude Codeセッションを実現。`.worktreeinclude`で.envなどのgitignored fileを自動コピー
- **セッション管理**：`claude --continue`（最新再開）・`claude --resume`（ピッカー）・`/rename`で名前付け・`--fork-session`で分岐。セッションはディレクトリ単位で保存
- **拡張思考**：デフォルト有効。努力レベルは`/effort`で調整。`Option+T`/`Alt+T`でトグル。`ultrathink`キーワードでそのターンの思考量を増加
- **非対話型（headless）モード**：`claude -p "prompt"`でCI/スクリプト統合。`--output-format json/stream-json`で構造化出力
- **スケジュール実行**：ルーチン（クラウド）・デスクトップスケジュール・GitHub Actions・`/loop`の4オプション

## 引用・データ

- `claude --worktree feature-auth`：`.claude/worktrees/feature-auth/`に新ブランチで作成
- セッションピッカーのショートカット：↑↓で移動、Spaceでプレビュー、Ctrl+Rで名前変更、Ctrl+Aで全プロジェクト表示

## 関連ページ

- [[concepts/plan-mode]]
- [[concepts/subagents]]
- [[concepts/context-window-management]]
- [[concepts/agentic-loop]]
