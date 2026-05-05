---
type: concept
title: "スキル"
created: 2026-05-05
sources: 5
tags: [extensibility, workflow, customization]
---

## 定義

Claude Codeの拡張機能の一つ。`.claude/skills/<name>/SKILL.md`という構成のMarkdownファイルで定義され、**オンデマンドで読み込まれるタスク固有の専門知識・ワークフロー指示**を提供する。CLAUDE.mdが常時読み込まれるのに対し、スキルはユーザーのリクエストと意味的にマッチした時のみコンテキストに追加される。

## ソース間の比較・統合

**[[sources/creating-first-skill]]**（Academyコース）：
- ディレクトリ名＝スキル名の規則。`SKILL.md`（大文字）のみ有効
- 起動時に名前とdescriptionのみロード、マッチング後に全コンテンツをロード
- 優先順位：エンタープライズ(1) > 個人(2) > プロジェクト(3) > プラグイン(4)
- 変更後は**Claude Codeを再起動**しないと反映されない

**[[sources/skill-configuration-multifile]]**（Academyコース）：
- 必須フィールド：`name`（kebab-case・64文字以内）・`description`（1,024文字以内）
- オプション：`allowed-tools`（ツール制限）・`model`（モデル指定）
- SKILL.mdは**500行以内**推奨。大きなコンテンツは`references/`・`scripts/`・`assets/`へ分割
- スクリプトはコンテキストにロードせず実行（出力のみトークン消費）

**[[sources/skills-vs-other-features]]**（Academyコース）：
- CLAUDE.md（常時稼働）との使い分け：スキルはタスク固有・時々しか使わない知識
- サブエージェントとの使い分け：スキルは現在の会話に知識追加 / サブエージェントは独立コンテキストで委任実行
- フックとの使い分け：スキルはリクエスト駆動 / フックはイベント駆動

**[[sources/sharing-skills]]**（Academyコース）：
- 共有方法：リポジトリコミット / プラグイン（マーケットプレイス）/ エンタープライズ管理設定
- サブエージェントはスキルを自動継承しない。フロントマターの`skills`フィールドに明示的にリスト必要
- ビルトインエージェント（Explorer・Plan・Verify）はスキルにアクセス不可

**[[sources/troubleshooting-skills]]**（Academyコース）：
- 問題カテゴリ：発動しない / ロードされない / 間違ったスキル / 優先順位競合 / 実行時エラー
- 発動しない原因はほぼdescriptionフィールドの不一致

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- `/skill-name`で直接呼び出すワークフローも定義可能（`disable-model-invocation: true`）

## 未解決の問い・矛盾点

- descriptionの意味的マッチングの精度はモデル依存で不透明。複数スキルが同時マッチした場合の挙動は不明確
- 500行制限は「良い経験則」とされるが、実際の上限は不明

## 関連

- [[concepts/claude-md]]
- [[concepts/subagents]]
- [[concepts/hooks]]
- [[concepts/mcp-servers]]
- [[concepts/context-window-management]]
