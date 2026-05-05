---
type: concept
title: "MCPサーバー"
created: 2026-05-05
sources: 2
tags: [extensibility, integration, external]
---

## 定義

Model Context Protocol（MCP）に準拠したサーバーとの接続機能。`claude mcp add`コマンドで外部ツール（Notion・Figma・データベースなど）をClaude Codeに接続し、問題トラッカー・DBクエリ・監視データ・デザインツールなどをClaudeから直接操作できるようにする。スキルや他の拡張機能とは「外部サービスへの接続」という点で完全に別カテゴリ。

## ソース間の比較・統合

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- `claude mcp add`で接続。Notion・Figma・データベースなどが対象
- MCPツール定義はデフォルト遅延ロード（ツール検索でオンデマンド読み込み）
- `/mcp`でサーバーごとのコンテキストコストを確認可能

**[[sources/skills-vs-other-features]]**（Academyコース）：
- MCPサーバーはスキル・CLAUDE.md・フック・サブエージェントとは全く異なるカテゴリ
- 外部ツール統合に特化した機能で、他の機能との組み合わせで活用する

## 未解決の問い・矛盾点

- MCPサーバーのセキュリティリスク（外部サービスへのデータ送信）の評価基準

## 関連

- [[concepts/skills]]
- [[concepts/subagents]]
