# Wiki Index

Wikiの全ページカタログ。LLMは質問に答える前にここを読んで関連ページを特定する。
ingestのたびにLLMが更新する。

---

## Sources

- [[sources/token-saving-escalate-method]] — ClaudeCodeのエスカレート式トークン節約5ステップ（$200プランで3週間制限ゼロ）
- [[sources/claude-code-best-practices]] — Anthropic公式：コンテキスト管理・CLAUDE.md・パーミッション・自動化などのベストプラクティス
- [[sources/common-workflows]] — Anthropic公式：バグ修正・リファクタリング・PR作成・Git worktree並列セッションなどの実践ガイド
- [[sources/permission-modes]] — Anthropic公式：default/acceptEdits/plan/auto/dontAsk/bypassPermissionsの仕様と使い分け
- [[sources/how-claude-code-works]] — Anthropic公式：agentic loop・ツール・実行環境・セッション管理・安全機能のアーキテクチャ解説
- [[sources/skills-vs-other-features]] — Anthropic Academy：スキル・CLAUDE.md・サブエージェント・フック・MCPの比較と使い分け
- [[sources/sharing-skills]] — Anthropic Academy：スキルのリポジトリ共有・プラグイン配布・エンタープライズ展開・サブエージェントへの組み込み
- [[sources/troubleshooting-skills]] — Anthropic Academy：スキルが発動しない・ロードされない・優先順位競合・実行時エラーのデバッグ手順
- [[sources/creating-first-skill]] — Anthropic Academy：SKILL.md構成・意味的マッチング・スキル優先順位・作成チュートリアル
- [[sources/skill-configuration-multifile]] — Anthropic Academy：allowed-tools・段階的開示・複数ファイル構成などの高度なスキル設定

---

## Concepts

- [[concepts/agentic-loop]] — Claude Codeの中核動作原理（コンテキスト収集→実行→検証の繰り返し）
- [[concepts/context-window-management]] — すべてのベストプラクティスの根底にある最重要リソース管理
- [[concepts/plan-mode]] — 読み取り専用で調査・計画を行う安全なモード（67%トークン削減の根拠）
- [[concepts/skills]] — オンデマンドで読み込まれるタスク固有の専門知識・ワークフロー指示
- [[concepts/permission-modes]] — Claudeの自律性と監視のバランスを設定する6つのモード
- [[concepts/model-stacking]] — Haiku→Sonnet→Opusのエスカレート式モデル選択戦略
- [[concepts/claude-md]] — 全会話の開始時に自動読み込みされる永続的なプロジェクト指示ファイル
- [[concepts/subagents]] — 独立コンテキストで委任タスクを処理する特化型アシスタント
- [[concepts/hooks]] — イベント駆動で決定論的に自動実行されるワークフロー拡張
- [[concepts/mcp-servers]] — 外部ツール・サービスとの統合を提供するModel Context Protocolサーバー
- [[concepts/token-optimization]] — レート制限を回避しコストを削減するための実践的戦略群

---

## Entities

- [[entities/claude-code]] — Anthropicが開発したterminal/IDE/webで動くagentic AIコーディングアシスタント
- [[entities/anthropic]] — Claude Code開発元。公式ドキュメントとAcademyコンテンツを提供

---

## Analyses

（まだ分析ページがありません）
