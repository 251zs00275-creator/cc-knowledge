---
type: source
title: "Claude Code の仕組み"
created: 2026-05-05
lang: ja
tags: [architecture, official-docs]
original: "raw/Claude Code の仕組み.md"
---

## 要約

Anthropic公式ドキュメント。Claude Codeのコアアーキテクチャ（agentic loop）・組み込みツール・アクセスできるリソース・実行環境・セッション管理・チェックポイントと安全機能を体系的に解説。Claude Codeは「agentic ハーネス」として機能し、言語モデルに環境操作能力（ツール）を与えることでコーディングエージェントを実現する。

## 主要なポイント

- **agentic loop**：コンテキスト収集→アクション実行→結果検証を繰り返す。「モデル（推論）＋ツール（実行）」の2コンポーネント構成。任意のタイミングで中断・方向転換可能
- **組み込みツール5カテゴリ**：ファイル操作・検索・実行（シェル/テスト/git）・ウェブ・コードインテリジェンス（プラグイン要）
- **アクセスできるもの**：プロジェクトファイル・ターミナル・git状態・CLAUDE.md・自動メモリ（MEMORY.md先頭200行or25KB）・設定した拡張機能
- **実行環境**：ローカル（デフォルト）・クラウド（Anthropic管理VM）・リモートコントロール（ブラウザ経由でローカル制御）の3種
- **コンテキストウィンドウ管理**：満杯時に自動コンパクト。`/context`で使用状況確認。MCPツール定義はデフォルト遅延ロード
- **チェックポイント**：ファイル編集前にスナップショット作成。`Esc×2`または`/rewind`で巻き戻し可能。gitとは別管理

## 引用・データ

- 「Claude はファイルを読み、コマンドを実行し、変更を加え、あなたが見守ったり、方向を変えたり、完全に任せたりしながら、自律的に問題を解決できます」
- 自動メモリ：MEMORY.mdの最初の200行または25KBのいずれか先に達した方が各セッション開始時に読み込まれる

## 関連ページ

- [[concepts/agentic-loop]]
- [[concepts/context-window-management]]
- [[concepts/claude-md]]
- [[concepts/subagents]]
- [[concepts/permission-modes]]
- [[entities/claude-code]]
