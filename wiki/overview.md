# Overview

このWikiはClaude Code（Anthropicのagentic AIコーディングアシスタント）に関する知識ベースです。公式ドキュメント・Anthropic Academyコース・ユーザー視点の運用術を統合し、Claude Codeを効果的に活用するための参照先として機能します。

---

## このWikiで扱うテーマ

### Claude Codeの仕組み

Claude Codeはターミナルで動作する「agentic ハーネス」です。Claudeモデル（推論）と組み込みツール（実行）が協調して **アジェンティックループ**（コンテキスト収集→アクション実行→結果検証）を繰り返します。このループはユーザーが任意の時点で介入・方向転換できます。

詳細：[[concepts/agentic-loop]] / [[sources/how-claude-code-works]]

### コンテキストウィンドウ管理

ほぼすべてのベストプラクティスはこの1点に集約されます。コンテキストが満杯に近づくほどパフォーマンスが低下するため、`/clear`・`/compact`・Plan Mode・サブエージェント委任・CLAUDE.mdの適切な管理が重要です。

詳細：[[concepts/context-window-management]] / [[concepts/claude-md]]

### スキルシステム

Claude Codeの拡張機能の中核。`SKILL.md`ファイルで定義するオンデマンドの専門知識・ワークフロー指示です。CLAUDE.md（常時読み込み）・サブエージェント（独立コンテキスト実行）・フック（イベント駆動自動化）・MCPサーバー（外部ツール接続）と組み合わせて使います。

詳細：[[concepts/skills]] / [[sources/skills-vs-other-features]]

### トークン最適化

計画と実行の分離・チャット長管理・外部メモリ化・エスカレート式モデル選択・ツール別枠利用の5戦略。ユーザー実績として「$200/月プランで3週間レート制限ゼロ」「同タスクで67%のトークン削減」が報告されています。

詳細：[[concepts/token-optimization]] / [[concepts/model-stacking]] / [[sources/token-saving-escalate-method]]

---

## 主要ソース分類

| 種別 | 件数 | 内容 |
|---|---|---|
| 公式ドキュメント | 3 | 仕組み・ベストプラクティス・ワークフロー・パーミッション |
| Anthropic Academyコース | 4 | スキルの作成・設定・比較・共有・トラブルシューティング |
| ユーザー運用記事 | 1 | エスカレート式トークン節約術（X投稿） |

---

## 関連するエンティティ

- [[entities/claude-code]] — Anthropicが開発したagentic AIコーディングアシスタント
- [[entities/anthropic]] — 開発元。公式ドキュメントとAcademyコンテンツを提供
