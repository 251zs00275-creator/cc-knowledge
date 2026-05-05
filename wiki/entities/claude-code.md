---
type: entity
kind: work
title: "Claude Code"
created: 2026-05-05
sources: 5
tags: [tool, anthropic, coding-agent]
---

## 概要

Anthropicが開発したターミナルベースのagentic AIコーディングアシスタント。CLIツール・デスクトップアプリ（Mac/Windows）・VS Code/JetBrains IDE拡張・claude.ai/code・Slack統合などから使用可能。「質問に答えて待つチャットボット」ではなく、ファイルを読み取り・コマンドを実行し・変更を加え・自律的に問題を解決するエージェント。

## ソースへの登場

- **[[sources/how-claude-code-works]]**：アーキテクチャ（agentic loop・ツール・環境）を詳述。「agentic ハーネス」と定義
- **[[sources/claude-code-best-practices]]**：公式ベストプラクティス集。コンテキスト管理を中心に各種パターンを解説
- **[[sources/common-workflows]]**：日常タスクのステップバイステップガイド。Plan Mode・worktree・セッション管理を含む
- **[[sources/permission-modes]]**：パーミッションモードの仕様と使い分け
- **[[sources/token-saving-escalate-method]]**：$200/月プランでの効率的運用術（ユーザー視点）

## 関連

- [[entities/anthropic]]
- [[concepts/agentic-loop]]
- [[concepts/skills]]
- [[concepts/permission-modes]]
- [[concepts/claude-md]]
