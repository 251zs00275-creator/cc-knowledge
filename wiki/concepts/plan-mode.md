---
type: concept
title: "プランモード"
created: 2026-05-05
sources: 3
tags: [workflow, safety]
---

## 定義

Claude Codeのパーミッションモードの一つ。Claudeがファイルを編集・コマンドを実行せず、**読み取り専用ツールのみ使用して調査・計画を行うモード**。実装を開始する前にコードベースを探索し、変更の影響範囲と手順を計画として提示する。計画をユーザーが確認・修正してから実行に移れる。

## ソース間の比較・統合

**[[sources/permission-modes]]**（公式ドキュメント）：
- 計画モードでは読み取りのみ。パーミッションプロンプトはdefaultと同様
- 計画承認後のオプション：autoモードで開始 / acceptEditsで開始 / 手動レビューで開始 / フィードバック付き継続 / Ultraplanでブラウザレビュー
- `Ctrl+G`でデフォルトエディタで計画を開き直接編集可能

**[[sources/common-workflows]]**（公式ドキュメント）：
- `Shift+Tab`または`--permission-mode plan`で起動
- Plan Modeが有効な場面：マルチステップ実装・コード探索・インタラクティブ開発
- `AskUserQuestion`ツールで要件をインタラクティブに収集

**[[sources/token-saving-escalate-method]]**（ユーザー視点）：
- 計画フェーズと実行フェーズを分離するだけで67%のトークン削減
- 計画はHaikuなど安価なモデルで十分。Plan Modeはその思想を体現した機能

## 未解決の問い・矛盾点

- スコープが小さく明確なタスクはPlan Modeのオーバーヘッドがコストになる。「差分を1文で説明できるならスキップ」の基準が実用的な判断軸

## 関連

- [[concepts/agentic-loop]]
- [[concepts/permission-modes]]
- [[concepts/token-optimization]]
- [[concepts/context-window-management]]
