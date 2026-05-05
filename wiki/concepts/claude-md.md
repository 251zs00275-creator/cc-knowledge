---
type: concept
title: "CLAUDE.md"
created: 2026-05-05
sources: 3
tags: [configuration, persistence, workflow]
---

## 定義

Claude Codeが**すべての会話の開始時に自動読み込みする**特別なMarkdownファイル。プロジェクト固有の指示・コードスタイル・ワークフロールール・永続的なコンテキストを保存する仕組み。コードから推測できない情報をClaudeに伝えるための主要手段。

## ソース間の比較・統合

**[[sources/claude-code-best-practices]]**（公式ドキュメント）：
- `/init`でプロジェクト構造を分析して生成
- 含めるべき：Claude が推測できないBashコマンド・デフォルトと異なるコードスタイル・テスト指示・リポジトリエチケット・アーキテクチャ決定・開発環境の癖
- 除外すべき：Claude がコードを読めばわかること・標準言語規約・詳細APIドキュメント・頻繁に変わる情報
- 膨大すぎるとClaudeは半分を無視する。「削除して動作が変わるか？」で削ぎ落とす
- `@path/to/import`構文で追加ファイルをインポート可能

**[[sources/how-claude-code-works]]**（公式ドキュメント）：
- コンテキストウィンドウに含まれる（満杯時に上書きのリスク）
- 配置場所：`~/.claude/CLAUDE.md`（全セッション）/ `./CLAUDE.md`（プロジェクト共有）/ `./CLAUDE.local.md`（個人用・gitignore推奨）/ 親ディレクトリ / 子ディレクトリ（オンデマンド）
- 「Compact Instructions」セクションでコンパクション時の保持項目を制御

**[[sources/skills-vs-other-features]]**（Academyコース）：
- 「常時稼働のプロジェクト標準」に最適。頻度が低いタスク固有の知識はスキルに移した方が良い
- CLAUDE.md に書くべきか スキルにすべきかの基準：「これはすべての会話で必要か？」

## 未解決の問い・矛盾点

- CLAUDE.mdの最適な長さについて「簡潔に保て」以上の具体的なガイドラインが乏しい
- 自動メモリ（MEMORY.md）とCLAUDE.mdの役割分担が一部重複する

## 関連

- [[concepts/skills]]
- [[concepts/context-window-management]]
- [[concepts/token-optimization]]
