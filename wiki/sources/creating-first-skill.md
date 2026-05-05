---
type: source
title: "最初のスキルを作成する"
created: 2026-05-05
lang: ja
tags: [skills, tutorial, academy]
original: "raw/最初のスキルを作成する.md"
---

## 要約

Anthropic Academyコースのレッスン。スキルをゼロから作成する手順・SKILL.mdファイルの構成・Claude Codeがスキルをマッチングする仕組み・スキル優先順位を解説。PR説明スキルを例として、個人スキル（`~/.claude/skills/`）の作成からテストまでを実演する。

## 主要なポイント

- **スキルの構成**：名前付きディレクトリ（スキル名と一致）＋その中の`SKILL.md`。フロントマター（name・description）＋指示本文の2パート構成
- **起動時の挙動**：Claude Codeは起動時にスキルの名前と説明のみをロード。フルコンテンツはマッチング後にロード。ロード前に確認プロンプトが表示される
- **意味的マッチング**：ユーザーのリクエストとスキルのdescriptionを意味的に照合。「explain what this function does」は「explain code with visual diagrams」とマッチしうる
- **スキル優先順位**：エンタープライズ(1) > 個人(2) > プロジェクト(3) > プラグイン(4)。名前競合時は上位が優先
- **更新・削除**：`SKILL.md`を編集して更新、ディレクトリを削除して削除。**変更後はClaude Codeを再起動する必要がある**

## 引用・データ

```
# スキルディレクトリ作成例
mkdir -p ~/.claude/skills/pr-description

# SKILL.md フロントマター例
---
name: pr-description
description: Writes pull request descriptions. Use when creating a PR,
  writing a PR, or when the user asks to summarize changes for a pull request.
---
```

## 関連ページ

- [[concepts/skills]]
- [[sources/skill-configuration-multifile]]
- [[sources/troubleshooting-skills]]
