---
type: concept
title: "コンテキストウィンドウ管理"
created: 2026-05-05
sources: 3
tags: [core, performance, token]
---

## 定義

Claude Codeにおける最重要リソース管理の概念。コンテキストウィンドウには「全メッセージ・読み取ったファイル内容・コマンド出力・CLAUDE.md・自動メモリ・ロードされたスキル・システム指示」が蓄積する。ウィンドウが満杯に近づくほどLLMのパフォーマンスが低下し、古い指示を「忘れる」ようになる。

## ソース間の比較・統合

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- 「ほとんどのベストプラクティスは1つの制約（コンテキストウィンドウ）に基づいている」
- 関連のないタスク間で`/clear`を実行してリセット
- 2回失敗したら`/clear`＋新しい初期プロンプトで再スタートするのが最善
- `/compact <instructions>`でフォーカスを指定して圧縮。`/btw`でコンテキストに入れない質問

**[[sources/how-claude-code-works]]**（公式ドキュメント）：
- 満杯時に自動コンパクト（古いツール出力をクリア、会話を要約）
- CLAUDE.mdに「Compact Instructions」セクションを追加して保持項目を制御
- `/context`で使用状況確認。MCPツール定義は遅延ロード
- スキルはオンデマンドロード、サブエージェントは独立コンテキスト（膨張しない）

**[[sources/token-saving-escalate-method]]**（ユーザー視点）：
- チャットが長くなるほど1メッセージあたりのコストが雪だるま式増加
- 「1つの長いチャット < 3つの短いチャット」（効率面でも品質面でも）
- チャット最後に「全文脈を圧縮したプロンプトを生成して」と頼んで次チャットに引き継ぐ技法

## 未解決の問い・矛盾点

- 自動コンパクション時に保持される「重要な情報」の判断基準は不透明
- 長いセッションで文脈を積み上げるべきか、頻繁にクリアすべきか——タスク特性によって最適解が変わる

## 関連

- [[concepts/agentic-loop]]
- [[concepts/claude-md]]
- [[concepts/token-optimization]]
- [[concepts/subagents]]
- [[concepts/plan-mode]]
