# 変更：リソース最適化と技術スタック更新（v0.1 → v0.2、2026-12-14）
> **3行で**：管理者専用機能を公開パッケージから分離し、`search_icons` への React 名同梱・単一 SVG バンドル化・ローカルサーバー型ギャラリーへ刷新 ／ パッケージ肥大化・ツール往復トークン・手作業コスト・検索 0 件問題を一掃するため ／ 公開パッケージが 2MB 以下・10 ファイル以下になり、React 利用時は検索 1 回で完結する

## 🧭 判断してほしいこと
なし（既存の Q-01〜Q-03、R-01〜R-03 は継続。R-03 に npm 類似名フィルタ時のスコープ付き切替方針を追記）

## 差分
| ドキュメント | 節 / ID | 種別 | 変更前 → 変更後（1行） |
|---|---|---|---|
| 00_overview | D-02, D-05, D-06, D-11, D-14〜D-19 | 変更・追加 | レビュー指摘に基づく 10 項目の設計決定を記録・トレーサビリティ表を更新 |
| 01_requirements | REQ-002, REQ-003, REQ-006, REQ-008, REQ-010 | 変更 | 日本語複合語対応、一括取得、LLM 下書き省力化、ISC（Lucide 等）将来許容、検索 1 回完結を反映 |
| 02_user_stories | US-001〜US-006 | 変更 | バリアント別 React 名、複合語検索、一括 SVG 取得、ギャラリー直接保存・説明編集を受け入れ基準に反映 |
| 03_use_cases | UC-001〜UC-004 | 変更 | UC-001 で React 参照完結、UC-002 を複数 ID 一括化、UC-003 を `node:http` 直接保存に変更 |
| 04_functional_spec | FR-001〜FR-007, FR-009, FR-012 | 変更 | 作る側を開発スクリプト分離、`Intl.Segmenter`＋スコア加算検索、`svgo` 廃止、`aria-hidden="true"` 化、SDK 動的 import |
| 05_non_functional | NFR-001, NFR-003, NFR-008, NFR-009, NFR-011, NFR-014 | 変更 | Node.js 22 LTS 以上、配布 2MB 以下・10 ファイル以下、実行時 zod 検証省略を明記 |
| 06_ux_design | SCR-001 | 変更 | 静的 HTML + localStorage を廃止し、インライン SVG 配信＋`curated/*.json` 直接保存＋説明編集パネルに変更 |
| 07_architecture | 全体・技術スタック | 変更 | `scripts/` 分離、Node 22 LTS、`tsdown`、`Intl.Segmenter`、`svgo` 廃止、遅延読込アーキテクチャへ更新 |
| 08_database | TBL-001, TBL-007（追加）, SVG 規則 | 変更・追加 | `reactNames`（`IconSearch` / `IconSearchFilled`）化、個別 SVG 廃止→単一 `dist/icons.json` 追加、`<title>`+`aria-label` 常時付与廃止 |
| 09_api | API-001, API-002 | 変更 | API-001 に `package`・`reactNames` 同梱、API-002 を `ids: string[]` 一括対応・`html` 形式廃止・`filled` 分岐対応 |
| 10_diagrams | シーケンス図・状態遷移図 | 変更 | 1 回完結フロー、一括取得・部分エラー、ローカルサーバー直保存、下書き状態遷移に更新 |
| 11_tech_spec | 全体 | 変更 | 01〜10 の v0.2 変更を統合（公開 CLI と開発スクリプトのコマンド分離、パッケージ検証追加） |

## 影響範囲
```mermaid
flowchart LR
  REQ002[REQ-002/010 検索・トークン] --> FR006[FR-006 search_icons] --> API001[API-001]
  REQ003[REQ-003 コード・SVG取得] --> FR007[FR-007 get_icon] --> API002[API-002] --> TBL007[TBL-007 icons.json]
  REQ004[REQ-004/006 選定・説明] --> FR002[FR-002/003/005] --> SCR001[SCR-001 ギャラリー] --> TBL003[TBL-003/004]
  NFR014[NFR-009/014 Node22・2MB以下] --> FR004[FR-004/009/012] --> TBL001[TBL-001 catalog.jsonl]
```
- 影響を受けるが今回は変更していないもの：`API-003`（`list_categories` の入出力形式）、`ADR-001`（MCP 主＋SKILL.md 予備の方針）、`ADR-004`（目視選定の方針）

## 関連
- ADR：[ADR-002](../adr/ADR-002-typescript.md)（Node.js 22 LTS 以上に改訂）、[ADR-006](../adr/ADR-006-react-in-search-svg-on-demand.md)（[ADR-003](../adr/ADR-003-return-import-not-svg.md) を置換）、[ADR-007](../adr/ADR-007-permissive-sets-start-with-tabler.md)（[ADR-005](../adr/ADR-005-mit-only-tabler.md) を置換）、[ADR-008](../adr/ADR-008-separate-admin-scripts-from-package.md)（新規）
