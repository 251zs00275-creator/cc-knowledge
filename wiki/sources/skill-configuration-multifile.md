---
type: source
title: "設定および複数ファイルに関するスキル"
created: 2026-05-05
lang: ja
tags: [skills, advanced, academy]
original: "raw/設定および複数ファイルに関するスキル.md"
---

## 要約

Anthropic Academyコースのレッスン。スキルの高度な設定オプション（メタデータフィールド・有効な説明文の書き方・allowed-toolsによるツール制限・段階的開示による複数ファイル構成）を解説。効率的で保守しやすいスキル設計のベストプラクティスを提供する。

## 主要なポイント

- **メタデータフィールド**：`name`（必須・kebab-case・64文字以内）・`description`（必須・1,024文字以内・マッチングの核心）・`allowed-tools`（オプション）・`model`（オプション）
- **効果的な説明文の書き方**：「スキルは何をするのか？」「Claudeはいつそれを使うべきか？」の2問に答える。実際のリクエスト表現に合わせたキーワードを含める
- **allowed-tools**：スキル有効時にClaudeが使えるツールを制限。`Read, Grep, Glob, Bash`のみ許可した読み取り専用スキルなどセキュリティ配慮に有用
- **段階的開示（Progressive Disclosure）**：SKILL.mdは500行以内に収め、詳細は`references/`・`scripts/`・`assets/`サブディレクトリのファイルにリンク。必要時のみロードしてコンテキスト効率を保つ
- **スクリプトの効率的な利用**：スクリプトはその内容をコンテキストにロードせず実行。出力のみがトークンを消費するため、大きなロジックはスクリプト化が有効

## 引用・データ

```yaml
# allowed-tools使用例
---
name: codebase-onboarding
description: Helps new developers understand the system works.
allowed-tools: Read, Grep, Glob, Bash
model: sonnet
---
```

「SKILL.mdは500行以内。超える場合は参照ファイルへの分割を検討する」

## 関連ページ

- [[concepts/skills]]
- [[sources/creating-first-skill]]
- [[concepts/context-window-management]]
