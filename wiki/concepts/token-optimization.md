---
type: concept
title: "トークン最適化"
created: 2026-05-05
sources: 2
tags: [cost, efficiency, best-practice]
---

## 定義

Claude Codeの使用コストとレート制限到達を抑制するための実践的戦略群。トークン消費の主な発生源（コーディング・ビルド・長いコンテキスト）を特定し、計画/実行の分離・チャット長管理・外部メモリ・モデル選択・ツール別枠利用などの手法で効率を最大化する。

## ソース間の比較・統合

**[[sources/token-saving-escalate-method]]**（ユーザー視点の運用術）：
- テキストチャット自体はトークン消費が少ない。本当に消費するのはコーディング・ビルド・デザインの「実行系タスク」
- 5ステップ：計画分離（67%削減）/ チャット長管理 / 外部メモリ / モデルスタッキング / ツール別枠
- Project Instructionsに「トークン節約を意識して」の一文を入れるとClaudeがアドバイザーになる
- 使用量が残り20%を切ったらモードを意識的に切り替える（Haikuに切り替え、Extended Thinkingをオフ等）

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- コンテキストウィンドウ管理がすべてのベストプラクティスの根底
- `/clear`・`/compact`・`/rewind`・サブエージェント委任でコンテキスト制御
- CLAUDE.mdを肥大化させないこと（重要ルールが無視されるコストが発生）
- カスタムステータスラインでコンテキスト使用量を継続追跡

## 未解決の問い・矛盾点

- 「67%削減」「90%のタスクはOpus不要」といった数値はユーザー個人の体験から来るものであり、一般化できるかは不明

## 関連

- [[concepts/context-window-management]]
- [[concepts/model-stacking]]
- [[concepts/plan-mode]]
- [[concepts/claude-md]]
