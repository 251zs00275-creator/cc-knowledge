---
type: concept
title: "フック"
created: 2026-05-05
sources: 2
tags: [automation, workflow, events]
---

## 定義

Claude Codeのワークフロー内の特定ポイントで自動的にスクリプトを実行する仕組み。`.claude/settings.json`で設定する。CLAUDE.mdの指示とは異なり「決定論的」であり、アクションが確実に発生することを保証する。「Claudeが常にやること」の自動化に最適。

## ソース間の比較・統合

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- イベント例：ファイル編集後・ツール呼び出し前など
- `PreToolUse`・`PermissionRequest`フックでカスタムパーミッションロジックも実装可能
- Claudeがフックを書くことができる（「すべてのファイル編集後にeslintを実行するフックを書く」）
- `/hooks`コマンドで設定確認

**[[sources/skills-vs-other-features]]**（Academyコース）：
- フックはイベント駆動、スキルはリクエスト駆動——この区別が最重要
- フックの用途：ファイル保存のたびに実行すべき操作・特定ツール呼び出し前の検証・Claudeの行動による自動的な副作用

## 未解決の問い・矛盾点

- CLAUDE.md指示とフックの使い分け：「Claudeに指示する」vs「決定論的に強制する」の選択基準

## 関連

- [[concepts/skills]]
- [[concepts/claude-md]]
- [[concepts/permission-modes]]
