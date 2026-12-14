# 11. 技術仕様書
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：[01](01_requirements.md)〜[10](10_diagrams.md)

> **3行で**
> 1. iconkit は `ikki-server` に 1 プロセス常駐し、Streamable HTTP MCP（`POST /mcp`）と同居 Web UI で SVG アセットを管理する個人用サーバーです。
> 2. 初期データ 0 件の `node:sqlite`（WAL モード、`data/iconkit.db`）から始め、検索（SVG 除外）・一括取得・登録/更新・削除を提供します。
> 3. 非ローカル待ち受け時の `ICONKIT_TOKEN` 必須フェイルセーフ、Host / Origin 検証、許可リスト方式の SVG サニタイズ、厳格な CSP、自動バックアップを備えます。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | おすすめ | 決まらないと止まるもの | 詳細 |
|---|---|---|---|---|---|
| R-01 | リスク | AI がアセット集を使わず絵文字・自作 SVG を使う、または無確認登録する | ツール説明で検索優先・確認後登録を案内し、AI 登録分は「要確認」に溜めて Web UI で確認する | FR-002, FR-004 | [04](04_functional_spec.md), [09](09_api.md) |
| R-02 | リスク | 不正な SVG による XSS、スタイル・ID 衝突、DB 肥大化 | 許可リスト方式サニタイズ、64KB 上限、厳格な CSP | FR-006, NFR-006 | [08](08_database.md), [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md) |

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
- [5. インターフェース](#5-インターフェースapi一覧外部連携)：MCP 5 ツール＋Web UI 用 REST 7 API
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
- 技術：TypeScript、Node.js 22.13+（稼働環境 v26.14.0）、`node:sqlite`（WAL）、`zod`、`Intl.Segmenter`、`htmlparser2` + `dom-serializer`（SVG サニタイズ）、バニラ HTML/CSS/TS（`tsc` のみでビルド）、`vitest`。詳細：[07_architecture.md](07_architecture.md)。

## 3. 機能概要（FR一覧と優先度）
- 基盤・保護：`FR-001` 起動・リクエスト保護・認証（Must）、`FR-006` SVG サニタイズ（Must）、`FR-009` Web ログイン（Must）、`FR-010` 自動バックアップ（Should）。
- MCP ツール：`FR-002` `search_icons`（Must）、`FR-003` `get_icon` 一括取得（Must）、`FR-004` `register_icon`（Must）、`FR-005` `list_categories` / `delete_icon`（Should）。
- Web UI：`FR-007` 一覧・検索・プレビュー・コピー（Must）、`FR-008` D&D 一括登録・編集（楽観ロック・ID 変更）・確認済みにする・削除（Must）。詳細：[04_functional_spec.md](04_functional_spec.md)。

## 4. データモデル（ER図・主要テーブル要約）
- `TBL-001` `icons`：SVG 本体・`style`（`outline`/`filled`/`custom`）・`category`・`description`・`use_when_json`・`avoid_for`・`aliases_json`・`svg_bytes`・`source`・`source_type`（作成経路 `mcp`/`web`・不変）・`needs_review`（要確認）・日時。
- `TBL-002` `icon_tags`：`icon_id`（削除・ID 変更とも CASCADE）と `tag` の複合主キー正規化テーブル。スキーマ版数は `PRAGMA user_version` で管理。詳細：[08_database.md](08_database.md)。

## 5. インターフェース（API一覧・外部連携）
- MCP（`POST /mcp`）：`API-001 search_icons`、`API-002 get_icon`、`API-003 register_icon`、`API-004 list_categories`、`API-005 delete_icon`。
- REST：`API-006 GET /health`、`API-007 GET /api/icons`、`API-008 POST /api/icons`（単体/複数一括）、`API-009 PATCH /api/icons/:id`、`API-010 DELETE /api/icons/:id`、`API-011 POST /api/auth/login|logout`、`API-012 POST /api/icons/:id/review`。詳細：[09_api.md](09_api.md)。

## 6. 画面構成（画面遷移図・画面一覧）
- `SCR-001` アセット一覧・管理画面（`/`）：検索・フィルタ・サイズ/明暗切替・1 クリックコピー・D&D 一括登録・右ペイン編集/削除。
- `SCR-002` ログイン画面（`/login`）：`ICONKIT_TOKEN` 有効時の Cookie 認証。詳細：[06_ux_design.md](06_ux_design.md)。

## 7. 非機能要件への対応方針（NFRごとの実現手段）
- 起動 1 秒・p95 50ms 以内・5,000 件対応：メモリ上の検索索引（書き込み時に差分反映）、`node:sqlite` WAL モードとインデックス、軽量 Hono ルーティング。
- 検索 1,500 トークン以内：`search_icons` から `svg` を除外し、`get_icon(ids)` で一括返却。詳細：[05_non_functional.md](05_non_functional.md)。

## 8. セキュリティ設計（認証・認可・入力検証・秘密情報管理）
- 待ち受け制御：`ICONKIT_TOKEN` 未設定は `127.0.0.1` / `::1` / `localhost` のみ許可し、非ループバック時は起動拒否。
- リクエスト保護：無認証時の非ループバック `Host`・プロキシ系ヘッダーを 403、`Origin` 不一致を 403、書き込みの非 JSON を 415（CSRF・DNS リバインディング対策、ADR-014）。
- 認証・制限：SHA-256 後のタイミングセーフ比較、HMAC 署名の `HttpOnly; SameSite=Strict` Cookie（30 日）、ログイン 1 分 10 回超で 429。MCP から確認済みアイコンの上書き・削除は不可（D-50）。
- SVG 保護：64KB 上限、構文木＋許可リスト（`<style>` 拒否、内部参照以外の `href`・`url()` 除去、内部 ID 付け替え）、Web UI への厳格な CSP 送出。個人情報は扱わない。

## 9. エラーハンドリング・ログ・監視
- 共通エラー JSON（`INVALID_ARGUMENT`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `STALE_WRITE`, `PAYLOAD_TOO_LARGE`, `UNSUPPORTED_MEDIA_TYPE`, `UNSAFE_SVG`, `RATE_LIMITED`）。
- 標準出力へ JSON Lines ログ（MCP ツール呼び出しを含む。トークン・Cookie・SVG 本体は非出力）を出し、`systemd`（`journald`）で監視・自動再起動する。
- KPI 計測：`journalctl -u iconkit -o cat | jq 'select(.tool=="search_icons")'` で検索回数と 0 件率を集計する。

## 10. 環境・設定（環境変数一覧・各エージェント接続例）
| 環境変数 | 必須 | 既定値 | 用途 |
|---|---|---|---|
| `HOST` | × | `127.0.0.1` | 待ち受けホスト（ループバック以外は `ICONKIT_TOKEN` 必須） |
| `PORT` | × | `3840` | 待ち受けポート |
| `ICONKIT_DB_PATH` | × | `./data/iconkit.db` | SQLite ファイルパス |
| `ICONKIT_TOKEN` | 条件付 | なし | Bearer Token / Web ログイントークン / Cookie 署名鍵（32 文字以上） |
| `ICONKIT_BACKUP_DIR` | × | `<DB と同じ場所>/backups` | 自動バックアップの保存先 |
| `ICONKIT_BACKUP_KEEP` | × | `14` | バックアップ保持世代数 |

<details>
<summary>主要エージェントの Streamable HTTP MCP 接続設定例</summary>

| エージェント | 設定先 | 記述例（ローカル `127.0.0.1` / トークンあり時は `headers` 追加） |
|---|---|---|
| Claude Code | `.mcp.json` | `"iconkit": { "type": "http", "url": "http://127.0.0.1:3840/mcp" }` |
| Codex | `~/.codex/config.toml` | `[mcp_servers.iconkit]` に `url = "http://127.0.0.1:3840/mcp"`（認証時は `bearer_token_env_var = "ICONKIT_TOKEN"`） |
| pi | `~/.pi/agent/mcp.json` | `"iconkit": { "url": "http://127.0.0.1:3840/mcp" }` |
| OpenCode | `opencode.json` の `mcp` | `"iconkit": { "type": "remote", "url": "http://127.0.0.1:3840/mcp" }` |

各クライアントの設定キーはバージョンで変わりうるため、実装時に各公式ドキュメントで再確認する。

</details>

<details>
<summary>systemd ユーザーユニット例（~/.config/systemd/user/iconkit.service）</summary>

```ini
[Unit]
Description=iconkit SVG asset server
After=network-online.target

[Service]
WorkingDirectory=%h/iconkit
ExecStart=/usr/bin/env node dist/main.js
Environment=HOST=127.0.0.1 PORT=3840
EnvironmentFile=-%h/.config/iconkit/env
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```
`~/.config/iconkit/env`（権限 600）に `ICONKIT_TOKEN=...` を置く。ログアウト後も動かすには `loginctl enable-linger` を実行する。接続経路（D-49）として `tailscale serve --bg --https=443 http://127.0.0.1:3840` を併用する。

</details>

<details>
<summary>npm scripts</summary>

| コマンド | 内容 |
|---|---|
| `npm run dev` | `node --watch --experimental-strip-types src/main.ts`（Web UI は `tsc -w -p web`） |
| `npm run build` | `tsc -p .` と `tsc -p web`、`web/*.html`・`*.css` を `dist/web/` へコピー |
| `npm start` | `node dist/main.js` |
| `npm test` | `vitest run` |
| `npm run typecheck` | `tsc --noEmit` |

</details>

## 11. テスト方針
- 単体テスト（`vitest`）：
  - 検索：`"検索虫眼鏡"`・`"検索 アイコン"`・英語・1 文字語のみのクエリ、同点時の順位、トークン二重加算が起きないこと。
  - サニタイザー：`test/fixtures/unsafe/` に既知の攻撃 SVG（`<script>`、`on*`、`<animate attributeName="href">`、`<set>`、`<use href="data:…">`、`javascript:`（大文字・エンティティ混在）、`<foreignObject>`、外部 `url()`、DOCTYPE エンティティ）を置き、**サニタイズ結果に許可リスト外の要素・属性が 1 つも残らない**ことをプロパティとして検証。冪等性（2 回通して同一）、内部 ID 付け替えと参照書き換え、`<style>` 拒否、`viewBox` 補完、警告生成。
  - 認証：フェイルセーフ起動拒否、Cookie 署名検証・期限切れ・トークン変更での失効。
- 結合テスト：
  - MCP SDK クライアントで Streamable HTTP 接続（検索→一括取得→登録→`CONFLICT`→要確認の上書き→確認済みへの上書き `FORBIDDEN`→削除）、`get_icon` 合計 256KB 超の要素単位エラー。
  - REST：D&D 一括（一部失敗）、`STALE_WRITE`、ID 変更とタグ追従、確認済みにする、429。
  - RequestGuard：外部 `Origin`・非ループバック `Host`・`X-Forwarded-For` 付き・`text/plain` の書き込みがそれぞれ 403 / 415 になること。
- 性能：5,000 件のダミーデータで `search_icons` p95 50ms 以内（NFR-002/004）。

## 12. リスクと対策
- R-01（AI の絵文字代用・無確認登録）と R-02（不正 SVG XSS）は冒頭の表および [04_functional_spec.md](04_functional_spec.md) のとおり対策する。

## 13. 未決事項・Claude判断（おまかせ）で決めた項目
- 未決：なし（`Q-01`〜`Q-03` は D-29, D-49, D-50 で決定済み）。
- Claude 判断・定石（`D-10`, `D-24`〜`D-48` 等）：[00_overview.md の決定事項ログ](00_overview.md#決定事項ログ) に集約。

## 14. 参照ドキュメント
- [00_overview.md](00_overview.md) / [01_requirements.md](01_requirements.md) / [02_user_stories.md](02_user_stories.md) / [03_use_cases.md](03_use_cases.md)
- [04_functional_spec.md](04_functional_spec.md) / [05_non_functional.md](05_non_functional.md) / [06_ux_design.md](06_ux_design.md)
- [07_architecture.md](07_architecture.md) / [08_database.md](08_database.md) / [09_api.md](09_api.md) / [10_diagrams.md](10_diagrams.md)
- [adr/](adr/)（ADR-001〜014） / [changes/](changes/)
