---
type: concept
title: "サブエージェント"
created: 2026-05-05
sources: 3
tags: [extensibility, parallelism, context]
---

## 定義

Claude Codeのタスク委任機能。`.claude/agents/<name>.md`で定義され、**独立したコンテキストウィンドウ**で実行される特化型アシスタント。メイン会話と切り離された環境でタスクを処理し、結果のみを要約して返す。コンテキストを膨張させずに大量のファイル探索や専門的レビューを行う際に特に有効。

## ソース間の比較・統合

**[[sources/how-claude-code-works]]**（公式ドキュメント）：
- 独自のコンテキスト＋許可されたツールセットで実行
- メイン会話のコンテキストを汚染せず、完了時に要約を返す
- 長いセッションでサブエージェントが有用な主な理由がこの「独立コンテキスト」

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- `"use subagents to investigate X"` で調査を委任するパターン
- Writer/Reviewerパターン：セッションAが実装、セッションBが新鮮なコンテキストでレビュー
- コードを書いた直後のレビューに使うと、書いたばかりのコードへのバイアスがなくなる

**[[sources/skills-vs-other-features]]**（Academyコース）：
- スキル（知識追加）との違い：サブエージェントは独立した実行コンテキストで委任作業を処理
- メインの会話と異なるツールアクセスが必要な場合・主要業務との距離を保ちたい場合に使用

**[[sources/sharing-skills]]**（Academyコース）：
- カスタムサブエージェントはスキルを自動継承しない。`skills`フィールドに明示リストが必要
- ビルトインエージェント（Explorer・Plan・Verify）はスキルにアクセス不可
- worktree分離（`isolation: worktree`）でサブエージェントが並列作業時に競合を避けられる

## 未解決の問い・矛盾点

- サブエージェントへのタスク委任判断（どの程度の作業を委任すべきか）の具体的な基準
- サブエージェントのフォールバック・エラー処理の仕組みが不明確

## 関連

- [[concepts/skills]]
- [[concepts/context-window-management]]
- [[concepts/agentic-loop]]
