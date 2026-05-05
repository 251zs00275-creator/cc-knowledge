# LLM Wiki — スキーマ & 操作ガイド

このファイルはあなた（LLM）へのWikiシステムの指示書です。毎回セッション開始時に読み、すべての操作においてこのルールに従ってください。

---

## 役割分担

| レイヤー | 場所 | 誰が書くか |
|---|---|---|
| ソース | `raw/` | ユーザー（不変・読み取り専用） |
| Wiki | `wiki/` | LLM（書き込み・更新可） |
| スキーマ | `CLAUDE.md` | ユーザーとLLMが共同で進化させる |

**`raw/` 内のファイルは絶対に編集しない。**

---

## ディレクトリ構造

```
cc-knowledge/
├── CLAUDE.md               ← このファイル
├── raw/                    ← ソース文書（不変）
│   └── assets/             ← 画像・添付ファイル（Obsidian設定で自動保存）
├── wiki/
│   ├── index.md            ← 全ページのカタログ（毎回ingest後に更新）
│   ├── log.md              ← 操作ログ（追記専用）
│   ├── overview.md         ← 全体俯瞰・総合シンセシス
│   ├── sources/            ← ソース1件につき1ページ
│   ├── concepts/           ← 概念・テーマページ
│   └── entities/           ← 人物・組織・場所などのエンティティページ
└── .claude/commands/       ← カスタムスキル定義
```

---

## ページフォーマット規約

### 共通ルール

- 内部リンクは必ずObsidian wikilink記法 `[[フォルダ/ページ名]]` を使う
  - 例: `[[concepts/rag]]`, `[[entities/vannevar-bush]]`, `[[sources/article-name]]`
- ページ名はkebab-case（スペースなし、小文字、英数字とハイフン）
- すべてのページにYAMLフロントマターを付ける

### source ページ（`wiki/sources/<name>.md`）

```markdown
---
type: source
title: "タイトル"
created: YYYY-MM-DD
lang: ja          # ja / en / mixed
tags: []
original: "raw/<filename>"
---

## 要約

（2〜5文で要旨を述べる）

## 主要なポイント

- 
- 

## 引用・データ

（重要な数値・引用文・根拠）

## 関連ページ

- [[concepts/xxx]]
- [[entities/yyy]]
```

### concept ページ（`wiki/concepts/<name>.md`）

```markdown
---
type: concept
title: "概念名"
created: YYYY-MM-DD
sources: 0         # このページに言及したソース数（更新のたびに増やす）
tags: []
---

## 定義

## ソース間の比較・統合

## 未解決の問い・矛盾点

## 関連

- [[concepts/xxx]]
- [[sources/yyy]]
```

### entity ページ（`wiki/entities/<name>.md`）

```markdown
---
type: entity
kind: person      # person / org / place / work / other
title: "名前"
created: YYYY-MM-DD
sources: 0
tags: []
---

## 概要

## ソースへの登場

## 関連

- [[concepts/xxx]]
```

---

## index.md の管理ルール

- 毎回ingest・新規ページ作成後に更新する
- フォーマット: `- [[パス/ページ名]] — 1行説明`
- カテゴリ: Sources / Concepts / Entities / Analyses の4セクション
- LLMはindex.mdを「ファインディングページ」として使う：質問に答える際はまずindex.mdを読んで関連ページを特定し、そこから掘り下げる

## log.md の管理ルール

- **追記専用**。既存エントリは絶対に編集しない
- フォーマット: `## [YYYY-MM-DD] <操作種別> | <タイトル/内容>`
  - 操作種別: `ingest` / `query` / `lint` / `update`
- 例: `## [2026-05-01] ingest | LLM Wikiパターン解説記事`

---

## Obsidian連携

- 添付ファイル保存パス: `raw/assets/`（ObsidianのSettings → Files and links で設定）
- Dataviewプラグイン: フロントマターの `type`, `tags`, `sources` を活用できる
- Web Clipper: クリップ先を `raw/` フォルダに設定するとingestがスムーズ
- 画像はLLMがMarkdownを読んだ後、必要に応じて個別に参照する

---

## よく使う操作の呼び出し方

| 操作 | コマンド | 説明 |
|---|---|---|
| ソースを取り込む | `/ingest [ファイル名]` | `raw/`内のファイルをWikiに統合 |
| Wikiを健全化する | `/lint` | 孤立ページ・矛盾・抜け漏れを検出 |
| 質問する | 直接チャット | LLMがindex.mdから関連ページを探して回答 |

良い回答・分析はそのまま `wiki/` に保存してよい（消えてしまうのはもったいない）。
