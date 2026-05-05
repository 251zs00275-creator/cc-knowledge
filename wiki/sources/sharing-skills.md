---
type: source
title: "スキルの共有"
created: 2026-05-05
lang: ja
tags: [skills, sharing, enterprise, academy]
original: "raw/スキルの共有.md"
---

## 要約

Anthropic Academyコースのレッスン。スキルの3つの配布方法（リポジトリコミット・プラグイン/マーケットプレイス・エンタープライズ管理設定）と、カスタムサブエージェントへのスキル組み込み方法を解説。サブエージェントはスキルを自動継承しないという重要な注意点も説明する。

## 主要なポイント

- **リポジトリコミット**：`.claude/skills`にコミットするだけでクローン時に自動共有。チームコーディング標準・プロジェクト固有ワークフローに最適
- **プラグイン**：`skills/`ディレクトリをマーケットプレイス経由で配布。プロジェクト非依存の汎用スキルに向く
- **エンタープライズ管理設定**：管理者が組織全体に最高優先度で展開。`strictKnownMarketplaces`でプラグインインストール元を制限可能。必須基準・コンプライアンスに使用
- **サブエージェントとスキル**：ビルトインエージェント（Explorer・Plan・Verify）はスキルにアクセス不可。カスタムサブエージェント（`.claude/agents/`）はフロントマターの`skills`フィールドに明示的にリストした場合のみ使用可能
- **スキル優先順位**：エンタープライズ > 個人（`~/.claude/skills`）> プロジェクト（`.claude/skills`）> プラグイン

## 引用・データ

```yaml
# カスタムサブエージェントへのスキル組み込み例
---
name: frontend-security-accessibility-reviewer
tools: Bash, Glob, Grep, Read, WebFetch, Skill...
skills: accessibility-audit, performance-check
---
```

## 関連ページ

- [[concepts/skills]]
- [[concepts/subagents]]
