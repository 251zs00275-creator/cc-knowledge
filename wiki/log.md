# 操作ログ

追記専用。既存エントリは編集しない。

フォーマット: `## [YYYY-MM-DD] <操作種別> | <タイトル>`
操作種別: `ingest` / `query` / `lint` / `update`

grep例: `grep "^\#\# \[" wiki/log.md | tail -5`

---

## [2026-05-05] lint
- 孤立ページ: 0件, リンク切れ: 0件, index未登録: 0件
- 修正: index.md typo（terminanl→terminal）, concepts/model-stacking.md に公式ドキュメント2件を追加（sources: 1→3）

---

## [2026-05-05] ingest | 全10件一括取り込み（Claude Code 知識ベース初期構築）

- 作成: wiki/sources/token-saving-escalate-method.md
- 作成: wiki/sources/claude-code-best-practices.md
- 作成: wiki/sources/common-workflows.md
- 作成: wiki/sources/permission-modes.md
- 作成: wiki/sources/how-claude-code-works.md
- 作成: wiki/sources/skills-vs-other-features.md
- 作成: wiki/sources/sharing-skills.md
- 作成: wiki/sources/troubleshooting-skills.md
- 作成: wiki/sources/creating-first-skill.md
- 作成: wiki/sources/skill-configuration-multifile.md
- 作成: wiki/concepts/agentic-loop.md
- 作成: wiki/concepts/context-window-management.md
- 作成: wiki/concepts/plan-mode.md
- 作成: wiki/concepts/skills.md
- 作成: wiki/concepts/permission-modes.md
- 作成: wiki/concepts/model-stacking.md
- 作成: wiki/concepts/claude-md.md
- 作成: wiki/concepts/subagents.md
- 作成: wiki/concepts/hooks.md
- 作成: wiki/concepts/mcp-servers.md
- 作成: wiki/concepts/token-optimization.md
- 作成: wiki/entities/claude-code.md
- 作成: wiki/entities/anthropic.md
- 更新: wiki/overview.md
- 更新: wiki/index.md

---

## [2026-05-01] update | Wikiシステム初期化

- ディレクトリ構造を作成
- CLAUDE.md, index.md, log.md, overview.md を生成
- /ingest, /lint スキルを定義
