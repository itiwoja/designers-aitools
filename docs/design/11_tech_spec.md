# 11. 技術仕様書
- プロジェクト：iconkit ／ 版数：v0.3（2026-12-14） ／ インプット：[01](01_requirements.md)〜[10](10_diagrams.md)

> **3行で**
> 1. iconkit は `ikki-server` に 1 プロセス常駐し、Streamable HTTP MCP（`POST /mcp`）と同居 Web UI で SVG アセットを管理する個人用サーバーです。
> 2. 初期データ 0 件の `node:sqlite`（WAL モード、`data/iconkit.db`）から始め、検索（SVG 除外）・一括取得・登録/更新・削除を提供します。
> 3. 非ローカル待ち受け時の `ICONKIT_TOKEN` 必須フェイルセーフ、サーバー側 SVG サニタイズ、厳格な CSP を備えます。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | おすすめ | 決まらないと止まるもの | 詳細 |
|---|---|---|---|---|---|
| Q-01 | 未決 | Web UI の初期並び順 | 更新日時が新しい順 | SCR-001, API-007 | [06](06_ux_design.md), [09](09_api.md) |
| Q-02 | トレードオフ | 他 PC からの接続経路 | Tailscale 等のプライベート網＋`ICONKIT_TOKEN` | NFR-005 | [05](05_non_functional.md), [07](07_architecture.md) |
| R-01 | リスク | AI がアセット集を使わず絵文字・自作 SVG を使う、または無確認登録する | ツール説明で検索優先・確認後登録を案内し、Web UI に `mcp` フィルタを設ける | FR-002, FR-004 | [04](04_functional_spec.md), [09](09_api.md) |
| R-02 | リスク | 不正な SVG による Web UI 上の XSS や DB 肥大化 | 64KB 上限、サニタイズ、厳格な CSP | FR-006, NFR-006 | [05](05_non_functional.md), [08](08_database.md) |

## 全体図
```mermaid
flowchart LR
  Agent([AI エージェント]) -->|POST /mcp| Server[iconkit サーバー<br>Hono + MCP SDK]
  Owner([オーナー]) -->|Web UI| Server
  Server <--> DB[(data/iconkit.db<br>node:sqlite WAL)]
```
見てほしいところ：`ikki-server` 上の 1 プロセスと単一 SQLite ファイルだけで、複数 PC・複数エージェントからの参照と Web 管理が完結します。

## 要点
- [2. システム全体像](#2-システム全体像アーキテクチャ図技術スタック要約)：Node 22.13+・`Hono`・`node:sqlite`・`Intl.Segmenter`
- [5. インターフェース](#5-インターフェースapi一覧外部連携)：MCP 5 ツール＋Web UI 用 REST 6 API
- [8. セキュリティ設計](#8-セキュリティ設計認証認可入力検証秘密情報管理)：フェイルセーフ認証・SVG サニタイズ・CSP
- [10. 環境・設定](#10-環境設定環境変数一覧各エージェント接続例)：環境変数と各エージェントの HTTP MCP 設定例

---

## 詳細

## 1. 概要（目的・スコープ・対象読者）
- 目的：フロントエンド開発時に AI エージェントやオーナーが SVG アイコンを検索・一括取得・登録・整理できる個人用アセット集サーバーを提供する。
- スコープ：Streamable HTTP MCP サーバー、Web 管理 UI、SVG サニタイザー、SQLite 永続化。npm 公開・CLI/SKILL.md 配布・外部アイコンセット自動取込・マルチユーザー・CDN 配信は対象外。
- 対象読者：実装・運用を行うオーナー（1 名）。

## 2. システム全体像（アーキテクチャ図・技術スタック要約）
- 構成：`Hono` + `@hono/node-server` 上に `@modelcontextprotocol/sdk`（`StreamableHTTPServerTransport`）と REST API・静的 Web UI を統合した 1 プロセス常駐構成（`systemd` 管理）。
- 技術：TypeScript、Node.js 22.13+（稼働環境 v26.14.0）、`node:sqlite`（WAL）、`zod`、`Intl.Segmenter`、バニラ HTML/CSS/TS、`vitest`。詳細：[07_architecture.md](07_architecture.md)。

## 3. 機能概要（FR一覧と優先度）
- 基盤・保護：`FR-001` HTTP/MCP 起動・認証（Must）、`FR-006` SVG サニタイズ（Must）、`FR-009` Web ログイン（Must）。
- MCP ツール：`FR-002` `search_icons`（Must）、`FR-003` `get_icon` 一括取得（Must）、`FR-004` `register_icon`（Must）、`FR-005` `list_categories` / `delete_icon`（Should）。
- Web UI：`FR-007` 一覧・検索・プレビュー・コピー（Must）、`FR-008` D&D 一括登録・編集・削除（Must）。詳細：[04_functional_spec.md](04_functional_spec.md)。

## 4. データモデル（ER図・主要テーブル要約）
- `TBL-001` `icons`：SVG 本体・`style`（`outline`/`filled`/`custom`）・`category`・`description`・`use_when_json`・`avoid_for`・`aliases_json`・`source`・`source_type`（`mcp`/`web`）・日時。
- `TBL-002` `icon_tags`：`icon_id`（CASCADE 削除）と `tag` の複合主キー正規化テーブル。詳細：[08_database.md](08_database.md)。

## 5. インターフェース（API一覧・外部連携）
- MCP（`POST /mcp`）：`API-001 search_icons`、`API-002 get_icon`、`API-003 register_icon`、`API-004 list_categories`、`API-005 delete_icon`。
- REST：`API-006 GET /health`、`API-007 GET /api/icons`、`API-008 POST /api/icons`（単体/複数一括）、`API-009 PATCH /api/icons/:id`、`API-010 DELETE /api/icons/:id`、`API-011 POST /api/auth/login|logout`。詳細：[09_api.md](09_api.md)。

## 6. 画面構成（画面遷移図・画面一覧）
- `SCR-001` アセット一覧・管理画面（`/`）：検索・フィルタ・サイズ/明暗切替・1 クリックコピー・D&D 一括登録・右ペイン編集/削除。
- `SCR-002` ログイン画面（`/login`）：`ICONKIT_TOKEN` 有効時の Cookie 認証。詳細：[06_ux_design.md](06_ux_design.md)。

## 7. 非機能要件への対応方針（NFRごとの実現手段）
- 起動 1 秒・p95 50ms 以内・5,000 件対応：`node:sqlite` WAL モードとインデックス、軽量 Hono ルーティング。
- 検索 1,500 トークン以内：`search_icons` から `svg` を除外し、`get_icon(ids)` で一括返却。詳細：[05_non_functional.md](05_non_functional.md)。

## 8. セキュリティ設計（認証・認可・入力検証・秘密情報管理）
- 待ち受け制御：`ICONKIT_TOKEN` 未設定は `127.0.0.1` / `::1` のみ許可し、非ループバック時は起動拒否。
- 認証・制限：タイミングセーフ比較（`crypto.timingSafeEqual`）、`HttpOnly; SameSite=Strict` Cookie、ログイン 1 分 10 回超で 429。
- SVG 保護：64KB 上限、`<script>`・`<foreignObject>`・`on*`・危険 URI 除去、Web UI への厳格な CSP 送出。個人情報は扱わない。

## 9. エラーハンドリング・ログ・監視
- 共通エラー JSON（`INVALID_ARGUMENT`, `UNAUTHORIZED`, `NOT_FOUND`, `CONFLICT`, `PAYLOAD_TOO_LARGE`, `UNSAFE_SVG`）。
- 標準出力/エラー出力へ構造化ログ（トークン値は非出力）を出し、`systemd`（`journald`）で監視・自動再起動する。

## 10. 環境・設定（環境変数一覧・各エージェント接続例）
| 環境変数 | 必須 | 既定値 | 用途 |
|---|---|---|---|
| `HOST` | × | `127.0.0.1` | 待ち受けホスト（ループバック以外は `ICONKIT_TOKEN` 必須） |
| `PORT` | × | `3840` | 待ち受けポート |
| `ICONKIT_DB_PATH` | × | `./data/iconkit.db` | SQLite ファイルパス |
| `ICONKIT_TOKEN` | 条件付 | なし | Bearer Token / Web ログイントークン |

<details>
<summary>主要エージェントの Streamable HTTP MCP 接続設定例</summary>

| エージェント | 設定先 | 記述例（ローカル `127.0.0.1` / トークンあり時は `headers` 追加） |
|---|---|---|
| Claude Code | `.mcp.json` | `"iconkit": { "type": "http", "url": "http://127.0.0.1:3840/mcp" }` |
| Codex | `~/.codex/config.toml` | `[mcp_servers.iconkit]` に `url = "http://127.0.0.1:3840/mcp"`（認証時は `bearer_token_env_var = "ICONKIT_TOKEN"`） |
| pi | `~/.pi/agent/mcp.json` | `"iconkit": { "url": "http://127.0.0.1:3840/mcp" }` |
| OpenCode | `opencode.json` の `mcp` | `"iconkit": { "type": "remote", "url": "http://127.0.0.1:3840/mcp" }` |

</details>

## 11. テスト方針
- 単体テスト（`vitest`）：`Intl.Segmenter` 日本語複合語検索・ストップワード・スコア順、SVG サニタイザー（XSS 除去・64KB 超過・`viewBox` 補完・`aria-hidden` 付与）、認証フェイルセーフ。
- 結合テスト：Hono + MCP SDK クライアントでの Streamable HTTP 接続（検索→一括取得→登録→`CONFLICT`→上書き→削除）、Web REST（D&D 一括・Cookie 認証・429 レート制限）。

## 12. リスクと対策
- R-01（AI の絵文字代用・無確認登録）と R-02（不正 SVG XSS）は冒頭の表および [04_functional_spec.md](04_functional_spec.md) のとおり対策する。

## 13. 未決事項・Claude判断（おまかせ）で決めた項目
- 未決・トレードオフ：`Q-01`（Web UI 初期並び順）、`Q-02`（他 PC からの接続経路）。
- Claude 判断・定石（`D-10`, `D-24`〜`D-28` 等）：[00_overview.md の決定事項ログ](00_overview.md#決定事項ログ) に集約。

## 14. 参照ドキュメント
- [00_overview.md](00_overview.md) / [01_requirements.md](01_requirements.md) / [02_user_stories.md](02_user_stories.md) / [03_use_cases.md](03_use_cases.md)
- [04_functional_spec.md](04_functional_spec.md) / [05_non_functional.md](05_non_functional.md) / [06_ux_design.md](06_ux_design.md)
- [07_architecture.md](07_architecture.md) / [08_database.md](08_database.md) / [09_api.md](09_api.md) / [10_diagrams.md](10_diagrams.md)
- [adr/](adr/)（ADR-001〜012） / [changes/](changes/)
