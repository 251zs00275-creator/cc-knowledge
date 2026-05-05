---
type: concept
title: "モデルスタッキング（エスカレート式）"
created: 2026-05-05
sources: 3
tags: [cost, efficiency, model-selection]
---

## 定義

コスト効率を最大化するためのモデル選択戦略。最も安価・軽量なモデルから始め、タスクの複雑さに応じて必要な場合のみ上位モデルに切り替える「エスカレート方式」。「最も賢いモデルを常に使えば間違いない」という誤った前提を否定し、タスク特性とモデル能力のマッチングを重視する。

## ソース間の比較・統合

**[[sources/how-claude-code-works]]**（公式ドキュメント）：
- 利用可能なモデルはトレードオフが異なる。「Sonnet はほとんどのコーディングタスクをうまく処理する。Opus は複雑なアーキテクチャ上の決定に対してより強力な推論を提供する」
- セッション中に `/model` で切り替えるか、`claude --model <name>` で起動時に指定可能
- モデル切り替えは分類器（auto mode）の可用性に影響しない（分類器はサーバー設定で独立）

**[[sources/common-workflows]]**（公式ドキュメント）：
- 拡張思考（Extended Thinking）はデフォルト有効。努力レベル（effort level）は `/effort` で調整可能
- `ultrathink` キーワードをプロンプトに含めるとそのターンの思考量を増加（努力レベル自体は変更しない）
- 努力レベルをサポートするモデルは「適応的推論」を使用：タスクに応じて思考トークンを動的に割り当て

**[[sources/token-saving-escalate-method]]**（ユーザー視点の運用術）：
- 推奨順序：Haiku（軽いタスク・ブレスト・計画）→ Sonnet（中程度のタスク）→ Opus（重いタスク・最終仕上げ）
- 「90%のタスクはOpus以外で十分。Opusが本当に必要なのは残り10%」
- 追加チューニング：Extended Thinking は普段OFF / Styles を「Concise」に設定 / Low Effortモード活用 / 単純タスクは外部の安価なモデル（Kimi・DeepSeekなど）で代替

## 統合された知見

公式ドキュメントと実践知が一致している点：
- Sonnet がほとんどのコーディングタスクに十分（公式）= 90%はOpus不要（ユーザー経験）
- 拡張思考（Extended Thinking）はコストが高いため選択的に使用する（両者共通）

公式ドキュメントにない実践知（ユーザー記事由来）：
- 計画フェーズに Haiku を使う具体的な手法
- Concise スタイル設定・Low Effort モードの活用

## 未解決の問い・矛盾点

- 「90%のタスクはOpus不要」は個人の主観的な体験に基づく。タスク複雑さの客観的な判断基準は公式には示されていない
- 適応的推論（Opus 4.7）では effort level の概念が変わるため、従来のエスカレート式の適用方法が変化する可能性がある

## 関連

- [[concepts/token-optimization]]
- [[concepts/plan-mode]]
- [[concepts/context-window-management]]
