# 04. 機能仕様
- プロジェクト：iconkit ／ 版数：v0.3（2026-12-14） ／ インプット：[03_use_cases.md](03_use_cases.md)

> **3行で**
> 1. サーバー起動・認証（FR-001）、MCP 読み書き 5 ツール（FR-002〜005）、SVG サニタイズ（FR-006）、Web 管理 UI（FR-007〜009）の 9 機能で構成します。
> 2. 検索は `Intl.Segmenter`（`ja`）による単語分割＋重み付きスコア加算、SVG は登録時に必ずサニタイズと `aria-hidden="true"` 付与を行います。
> 3. すべてのデータ操作は SQLite（`TBL-001`, `TBL-002`）に即時永続化され、MCP と Web UI で同じ最新状態を参照します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-01 | リスク | AI がアセット集を使わず絵文字・自作 SVG を使う、または無確認で低品質な SVG を登録する | — | `search_icons` / `register_icon` のツール説明に案内を明記し、Web UI に `sourceType: "mcp"` フィルタを設ける | [FR-002](#fr-002search_icons日本語複合語タグ検索), [FR-004](#fr-004register_icon登録更新) |
| R-02 | リスク | 不正な SVG による Web UI 上の XSS や DB 肥大化 | — | 登録・更新時のサーバー側サニタイズ、64KB 上限、厳格な CSP を適用する | [FR-006](#fr-006svg-サニタイズ軽量正規化) |

## 全体図
```mermaid
flowchart TB
  Req[HTTP リクエスト] --> FR1[FR-001 認証・ルーティング]
  FR1 -->|/mcp| MCP[FR-002 search / FR-003 get / FR-004 register / FR-005 categories・delete]
  FR1 -->|/api/*・/| Web[FR-007 閲覧・コピー / FR-008 D&D登録・編集・削除 / FR-009 ログイン]
  MCP --> San[FR-006 SVG サニタイズ]
  Web --> San
  San --> DB[(SQLite TBL-001・TBL-002)]
```
見てほしいところ：MCP 経由と Web UI 経由のどちらの書き込みも必ず `FR-006 SVG サニタイズ` を通過してから SQLite に入ります。

## 要点
- [機能一覧](#機能一覧)：`FR-001`〜`FR-009`（Must 8 件、Should 1 件）
- [FR-002](#fr-002search_icons日本語複合語タグ検索)：`Intl.Segmenter` 単語分割と重み付きスコア表
- [FR-004](#fr-004register_icon登録更新) / [FR-006](#fr-006svg-サニタイズ軽量正規化)：上書き保護と危険要素除去ルール
- [FR-007 / FR-008](#fr-007web-ui-一覧検索プレビューコピー)：Web 管理 UI と複数 D&D 一括投入
- [権限マトリクス](#権限マトリクス)と [ステータス定義](#スタイル登録経路の定義)

---

## 詳細

## 機能一覧
| ID | 機能名 | 概要 | 関連UC | 優先度 |
|---|---|---|---|---|
| FR-001 | Streamable HTTP 起動・認証 | HTTP/MCP 待ち受け、`ICONKIT_TOKEN` 認証、非ローカル無認証起動拒否 | UC-005 | Must |
| FR-002 | `search_icons`（日本語複合語・タグ検索） | 単語分割＋スコア加算検索。SVG 本体を除きメタデータ返却 | UC-001 | Must |
| FR-003 | `get_icon`（複数一括 SVG 取得） | 1〜20 件の ID から SVG 本体と詳細メタデータを一括返却 | UC-001 | Must |
| FR-004 | `register_icon`（登録・更新） | SVG とメタデータの検証・サニタイズ・SQLite 保存（既定上書き禁止） | UC-002 | Must |
| FR-005 | `list_categories` / `delete_icon` | カテゴリ・タグ集計一覧の取得、および指定 ID の削除 | UC-001, UC-002 | Should |
| FR-006 | SVG サニタイズ・軽量正規化 | 危険要素・属性の除去、`<svg>`/`viewBox` 検証、`aria-hidden="true"` 付与 | UC-002, UC-004 | Must |
| FR-007 | Web UI 一覧・検索・プレビュー・コピー | 条件絞込、サイズ・背景明暗切替、SVG ワンクリックコピー | UC-003 | Must |
| FR-008 | Web UI 単体/複数 D&D 登録・編集・削除 | D&D 一括投入・フォーム登録・メタデータ/SVG 編集・削除 | UC-003, UC-004 | Must |
| FR-009 | Web UI ログイン認証 | `ICONKIT_TOKEN` 有効時のログイン画面（`SCR-002`）と Cookie 発行 | UC-005 | Must |

## 機能詳細

### FR-001：Streamable HTTP 起動・認証 〔UC-005〕
- 概要：`Hono` + `@hono/node-server` で HTTP サーバーを起動し、`POST /mcp`（MCP）、`/api/*`（REST）、`/`（Web UI）、`/health` を提供する。
- 入力：環境変数 `HOST`（既定 `127.0.0.1`）、`PORT`（既定 `3840`）、`ICONKIT_DB_PATH`（既定 `./data/iconkit.db`）、`ICONKIT_TOKEN`（任意）。
- 処理：
  1. `HOST` がループバック（`127.0.0.1` / `::1` / `localhost`）以外かつ `ICONKIT_TOKEN` が未設定（または空文字）なら即座にエラー終了する（フェイルセーフ）。
  2. `GET /health` は認証不要で状態と登録件数を返す。
  3. `ICONKIT_TOKEN` 設定時は、`/mcp` は `Authorization: Bearer <TOKEN>`（タイミングセーフ比較 `crypto.timingSafeEqual`）、`/api/*`（`/api/auth/*` 除く）は Bearer または有効な HttpOnly Cookie を検証する。
- エラー：認証失敗時は `401 UNAUTHORIZED`（Web 画面 `/` は `/login` へ誘導）。

### FR-002：`search_icons`（日本語複合語・タグ検索） 〔UC-001〕
- 概要：日本語複合語・自然文・英語キーワードでアイコンを検索し、SVG 本体を除いて上位件数を返す（[API-001](09_api.md#api-001search_icons)）。
- 入力：`query`（必須文字列、1〜200 文字）、`category`（任意）、`style`（任意：`outline` | `filled` | `custom`）、`limit`（任意、既定 20、1〜50）。
- 処理：
  1. `query` を小文字化・NFKC 正規化し、空白記号で区切ったあと `Intl.Segmenter('ja', { granularity: 'word' })` で単語分割する。
  2. 汎用ストップワード（`アイコン`, `icon`, `svg`, `画像`, `ボタン`, `マーク`, `用`, `の` 等）を除去し、空になった場合は分割前の語を残す。
  3. `category` / `style` 指定があれば事前に絞り込む。
  4. 各トークンについて下表の重みで一致点を加算し、複数トークン一致時は `1 + 0.5 * (一致トークン数 - 1)` の倍率を掛ける。

  | 一致箇所 | 重み |
  |---|---|
  | `id` 完全一致 | 100 |
  | `id` の単語に一致（`-` 区切り・部分一致） | 45 |
  | `aliases` に一致 | 35 |
  | `tags` に一致 | 25 |
  | `description` に一致 | 15 |
  | `useWhen` に一致 | 12 |
  | `category` に一致 | 10 |

- 出力：スコア降順・同点時は更新日時降順で上位 `limit` 件（`id`, `style`, `category`, `tags`, `description`, `useWhen`, `sourceType`, `updatedAt`）と `hint`（SVG は `get_icon` で取得する旨、0 件時は絵文字代用禁止と `register_icon` の案内）。
- ビジネスルール：BR-01 検索レスポンスに `svg` 文字列を含めない。

### FR-003：`get_icon`（複数一括 SVG 取得） 〔UC-001〕
- 概要：1〜20 件のアイコン ID からサニタイズ済み SVG 本体と詳細メタデータを一括返却する（[API-002](09_api.md#api-002get_icon)）。
- 入力：`ids`（必須、`string[]`、1〜20 件）。
- 処理：重複排除しつつ順序を保って SQLite から取得し、未発見 ID ごとにレーベンシュタイン距離・部分一致による近似 ID 候補（最大 5 件）を添える。
- エラー：`ids` が空または 20 件超は `INVALID_ARGUMENT`、全件未発見は `isError: true`。

### FR-004：`register_icon`（登録・更新） 〔UC-002〕
- 概要：SVG アイコンを検証・サニタイズして新規登録または上書き更新する（[API-003](09_api.md#api-003register_icon)）。
- 入力：`id`（ケバブケース `^[a-z0-9]+(-[a-z0-9]+)*$`、1〜80 文字）、`svg`（1〜65,536 バイト）、`style`（既定 `custom`）、`category`（必須、1〜40 文字）、`description`（必須、1〜120 文字）、`useWhen`（任意、`string[]` 最大 5 件・各 40 文字以内）、`avoidFor`（任意、120 文字以内）、`aliases`（任意、`string[]` 最大 10 件）、`tags`（任意、`string[]` 最大 20 件）、`source`（任意、160 文字以内）、`overwrite`（任意、既定 `false`）。
- 処理：
  1. 既存 `id` があり `overwrite !== true` なら `CONFLICT` を返す。
  2. FR-006 で SVG をサニタイズ・正規化する。
  3. トランザクション内で `TBL-001` と `TBL-002` を登録/更新（`sourceType: "mcp"`）する。

### FR-005：`list_categories` / `delete_icon` 〔UC-001, UC-002〕
- `list_categories`（[API-004](09_api.md#api-004list_categories)）：総件数、カテゴリ別件数と代表 ID（最大 5 件）、上位タグ一覧（最大 30 件）を返す。
- `delete_icon`（[API-005](09_api.md#api-005delete_icon)）：指定 `id` を物理削除する。不在時は `NOT_FOUND`。

### FR-006：SVG サニタイズ・軽量正規化 〔UC-002, UC-004〕
- 概要：登録・更新されるすべての SVG に対してサーバー側で安全性と描画互換性を担保する。
- 処理：
  1. バイト長が 64KB（65,536 バイト）を超える場合は `PAYLOAD_TOO_LARGE` で拒否する。
  2. 先頭・末尾の XML 宣言/コメントを除き、ルートが単一の `<svg ...>...</svg>` であり `viewBox` 属性（または数値の `width`/`height` から `0 0 w h` を補完可能な状態）を持つことを検証する。
  3. `<script>`・`<foreignObject>`・`<iframe>`・`<object>`・`<embed>`・`<style>` 内の `@import` / `expression(`、すべての `on*` イベント属性、`javascript:` / `data:text/html` / 外部 URL `http(s)://` を含む `href`・`xlink:href` を除去する。
  4. ルート `<svg>` に `aria-hidden="true"` が無ければ付与し、余分な改行を圧縮して保存する。
- エラー：サニタイズ後に有効な描画要素が残らない、または `<svg>` でない場合は `UNSAFE_SVG`。

### FR-007：Web UI 一覧・検索・プレビュー・コピー 〔UC-003〕
- 概要：ブラウザからアセット集を閲覧・検索し、SVG をコピーする（`SCR-001`、[API-007](09_api.md#api-007get-apiicons)）。
- 機能：キーワード検索（150ms デバウンス）、カテゴリ・スタイル・登録経路（`all` / `mcp` / `web`）フィルタ、並び順切替（更新日時降順 / ID 昇順）、サイズ（20 / 24 / 32px）・背景（明 / 暗）切替、1 クリック SVG コピー、`mcp` 登録バッジ表示。

### FR-008：Web UI 単体/複数 D&D 登録・編集・削除 〔UC-003, UC-004〕
- 概要：Web UI から SVG を追加・修正・削除する（`SCR-001`、[API-008〜010](09_api.md#api-008post-apiicons)）。
- 機能：
  1. `.svg` ファイルの D&D / ファイル選択による複数一括プレビューと一括登録（ファイル名からケバブケース ID を自動提案し、重複時は UI 上で警告・上書きチェック選択可）。
  2. SVG 文字列貼付による単体登録。
  3. 詳細ドロワー/ペインでのメタデータおよび `svg` 本体の編集保存（`PATCH`）、削除確認ダイアログ後の削除（`DELETE`）。

### FR-009：Web UI ログイン認証 〔UC-005〕
- 概要：`ICONKIT_TOKEN` 設定時にブラウザセッションを保護する（`SCR-002`、[API-011](09_api.md#api-011post-apiauthlogin--post-apiauthlogout)）。
- 処理：トークン入力後、`POST /api/auth/login` で検証して `HttpOnly; SameSite=Strict; Path=/`（HTTPS 時は `Secure`）Cookie を発行する。

## 権限マトリクス
| 機能 | 未認証リクエスト | 認証済み（またはローカル無認証）オーナー / AI |
|---|---|---|
| `GET /health` | ○ | ○ |
| `SCR-002` `/login`・`POST /api/auth/login` | ○ | ○ |
| `POST /mcp`（FR-002〜005） | ×（`401`） | ○ |
| `GET/POST/PATCH/DELETE /api/icons*`（FR-007, FR-008） | ×（`401`） | ○ |
| `SCR-001` `/` | `/login` へ誘導（トークン有効時） | ○ |

## スタイル・登録経路の定義
| 項目 | 値 | 意味 |
|---|---|---|
| `style` | `outline` | 線画ベースのアイコン（`stroke="currentColor"` 等） |
| `style` | `filled` | 塗りベースのアイコン |
| `style` | `custom` | 多色・イラスト調・複合スタイルの SVG |
| `sourceType` | `mcp` | AI エージェントが MCP 経由で登録 |
| `sourceType` | `web` | オーナーが Web UI から登録 |

## このドキュメントで決まったこと
- [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md)：読み書き 5 ツール・SVG サニタイズ必須（FR-002〜006）
- D-18, D-26, D-27：`Intl.Segmenter` 検索、フェイルセーフ認証、64KB・危険要素除去ルール
