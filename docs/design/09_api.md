# 09. API 設計（MCP ツール + REST API）
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：[04_functional_spec.md](04_functional_spec.md)、[08_database.md](08_database.md)

> **3行で**
> 1. AI エージェント向けに `POST /mcp`（ステートレス Streamable HTTP・JSON 応答）で検索・一括取得・登録/更新・カテゴリ一覧・削除の 5 ツールを提供します。
> 2. Web UI 向けに `/health` と `/api/icons*`・`/api/auth/*` の REST API を同じ Hono サーバー上に同居させ、更新は楽観ロックで衝突を検出します。
> 3. 全リクエストに Host / Origin / Content-Type 検証をかけ、書き込みはすべて許可リスト方式サニタイズを通過します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-01 | リスク | AI がアセット集を使わず絵文字・自作 SVG を使う、または無確認で登録する | — | ツール説明に「検索優先・確認後登録」を明記し、AI 登録分は `needsReview: true` で Web UI の「要確認」に溜まる | [API-001](#api-001search_icons), [API-003](#api-003register_icon) |


## 全体図
```mermaid
sequenceDiagram
  actor A as AI エージェント
  participant M as POST /mcp
  A->>M: search_icons({ query: "検索虫眼鏡" })
  M-->>A: icons（ID・説明・タグ・svgBytes 等、SVG なし）
  alt 既存アイコンが見つかった
    A->>M: get_icon({ ids: ["search", "x"] })
    M-->>A: サニタイズ済み SVG 一覧を一括返却
  else 見つからず新規作成（ユーザー確認後）
    A->>M: register_icon({ id, svg, style, category, description, ... })
    M-->>A: created + warnings[]（Web UI の「要確認」に入る）
  end
```
見てほしいところ：検索と取得の分離でトークンを抑えつつ、無かったときだけ同じ MCP 接続上で登録・資産化まで完結できます。

## 要点
- [共通仕様](#共通仕様)：トランスポート、リクエスト保護、認証、上限、共通エラー
- [API 一覧](#エンドポイント--ツール一覧)：MCP 5 ツール（`API-001〜005`）+ REST 7 API（`API-006〜012`）
- [MCP ツール詳細](#mcp-ツール詳細)：入出力スキーマと例（折りたたみ）
- [REST API 詳細](#rest-api-詳細)：Web UI 用 CRUD・楽観ロック・認証 API

---

## 詳細

## 共通仕様
- ベース URL：`http://<HOST>:<PORT>`（既定 `http://127.0.0.1:3840`）。命名規則は camelCase JSON、日付は ISO 8601 UTC。
- MCP トランスポート：Streamable HTTP の**ステートレスモード**（`sessionIdGenerator: undefined`、`enableJsonResponse: true`）。リクエストごとに `McpServer` と `StreamableHTTPServerTransport` を生成して破棄する。`GET /mcp`・`DELETE /mcp` は `405 Method Not Allowed`。サーバー名 `iconkit`、バージョンは `package.json` に一致。
- リクエスト保護（[ADR-014](adr/ADR-014-request-origin-protection.md)、`/mcp`・`/api/*` 全体）：
  1. トークン未設定時、`Host` がループバック（`127.0.0.1` / `localhost` / `[::1]` + `:<PORT>`）以外、または `Forwarded` / `X-Forwarded-*` ヘッダーありなら `403 FORBIDDEN`。
  2. `Origin` ヘッダーがあり自オリジンと不一致なら `403 FORBIDDEN`。
  3. `POST` / `PATCH` / `DELETE` は `Content-Type: application/json` 必須（違反は `415 UNSUPPORTED_MEDIA_TYPE`）。CORS ヘッダーは返さない。
- 認証：`ICONKIT_TOKEN` 設定時は `Authorization: Bearer <TOKEN>`（MCP / REST 共通）またはセッション Cookie `iconkit_session`（REST のみ）が必須。未設定時（ループバック限定）は認証不要。
- ボディ上限：`/mcp` 512KB、`/api/icons`（POST 一括）4MB、その他 64KB。超過は `413 PAYLOAD_TOO_LARGE`。
- 共通エラーフォーマット（MCP は `isError: true` の `content[0].text` に同 JSON、REST は HTTP ステータス付き JSON）：

  ```json
  { "error": { "code": "INVALID_ARGUMENT", "message": "category not found: Foo", "suggestions": ["System", "Navigation"] } }
  ```

<details>
<summary>エラーコード一覧（10 種）</summary>

| code | HTTP | 意味 | 主な発生元 |
|---|---|---|---|
| `INVALID_ARGUMENT` | 400 | 入力値・形式・上限違反 | API-001〜003, API-007〜009 |
| `UNAUTHORIZED` | 401 | トークン欠如・不一致・Cookie 期限切れ | 全保護エンドポイント |
| `FORBIDDEN` | 403 | Host / Origin 検証違反、または MCP から確認済みアイコンへの上書き・削除（D-50） | 全エンドポイント, API-003, API-005 |
| `NOT_FOUND` | 404 | 対象 ID が存在しない | API-002, API-005, API-009, API-010, API-012 |
| `CONFLICT` | 409 | 既存 ID あり（`overwrite: false`）、または ID 変更先が既存 | API-003, API-008, API-009 |
| `STALE_WRITE` | 409 | 楽観ロック不一致（`expectedUpdatedAt` が現在値と異なる） | API-009, API-012 |
| `PAYLOAD_TOO_LARGE` | 413 | SVG 64KB 超、ボディ上限超、`get_icon` の合計上限超（要素単位） | API-002, API-003, API-008, API-009 |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | `Content-Type: application/json` 以外 | 書き込み系全般 |
| `UNSAFE_SVG` | 422 | `<svg>` 以外・`viewBox` 不正・`<style>` 要素・描画要素なし（`reason` 付き） | API-003, API-008, API-009 |
| `RATE_LIMITED` | 429 | ログイン失敗の連続 | API-011 |

</details>

## エンドポイント / ツール一覧
| ID | 種別 | 名前 / パス | 概要 | 認証 | 関連FR |
|---|---|---|---|---|---|
| API-001 | MCP Tool | `search_icons` | 日本語複合語・タグで検索（SVG なし） | 設定時 | FR-002 |
| API-002 | MCP Tool | `get_icon` | 複数 ID（1〜20 件）の SVG を一括取得 | 設定時 | FR-003 |
| API-003 | MCP Tool | `register_icon` | SVG を検証・サニタイズして新規登録／上書き | 設定時 | FR-004 |
| API-004 | MCP Tool | `list_categories` | カテゴリ別件数・代表 ID・上位タグを返す | 設定時 | FR-005 |
| API-005 | MCP Tool | `delete_icon` | 指定 ID のアイコンを削除 | 設定時 | FR-005 |
| API-006 | REST | `GET /health` | 死活確認 | なし | FR-001 |
| API-007 | REST | `GET /api/icons` | 一覧検索・フィルタ・ページング（SVG 含む） | 設定時 | FR-007 |
| API-008 | REST | `POST /api/icons` | 単体または配列（D&D 一括）の新規登録 | 設定時 | FR-008 |
| API-009 | REST | `PATCH /api/icons/:id` | メタデータ・SVG・ID の部分更新（楽観ロック） | 設定時 | FR-008 |
| API-010 | REST | `DELETE /api/icons/:id` | アイコン削除 | 設定時 | FR-008 |
| API-011 | REST | `POST /api/auth/login` / `logout` | Web UI Cookie ログイン・ログアウト | 公開/Cookie | FR-009 |
| API-012 | REST | `POST /api/icons/:id/review` | 「確認済みにする」（`needsReview` を `false` に） | 設定時 | FR-008 |

## MCP ツール詳細

### API-001：`search_icons`
- 概要：`SearchEngine`（メモリ索引）で検索し、SVG を除いた候補を返す。
- ツール説明（そのまま `description` に入れる文）：「UI にアイコンが必要なときは、SVG を自作したり絵文字を使ったりする前に必ずこのツールを呼ぶこと。0 件なら別の語（英語・同義語）で再検索し、それでも無ければユーザーに確認してから `register_icon` で登録すること。」
- 入力：`query`（string 必須 1〜200 字）、`category`（string 任意・大文字小文字無視）、`style`（`"outline" | "filled" | "custom"` 任意）、`limit`（integer 任意 既定 20・1〜50）。
- 出力項目：`id`, `style`, `category`, `tags`, `description`, `useWhen`, `svgBytes`, `needsReview`, `updatedAt`。`aliases`・`avoidFor`・`source`・`sourceType` は含めない（`get_icon` で返す）。

<details>
<summary>API-001 レスポンス例（成功時・0 件時）</summary>

```json
{
  "query": "検索虫眼鏡",
  "total": 1,
  "icons": [
    {
      "id": "search",
      "style": "outline",
      "category": "System",
      "tags": ["find", "magnifier"],
      "description": "虫眼鏡。検索・見つける操作に使う",
      "useWhen": ["検索ボタン", "検索入力欄"],
      "svgBytes": 312,
      "needsReview": false,
      "updatedAt": "2026-12-14T04:00:00.000Z"
    }
  ],
  "hint": "使うアイコンの id が決まったら get_icon(ids) で SVG 本体を一括取得してください。"
}
```
0 件時は `icons: []` と `hint: "該当するアイコンがありません。絵文字で代用せず、別語で再検索するか list_categories で確認してください。新しく SVG を用意した場合はユーザー確認のうえ register_icon で登録できます。"` を返す。`category` が存在しない場合は `INVALID_ARGUMENT`（`suggestions` に近いカテゴリ）。

</details>

### API-002：`get_icon`
- 概要：1〜20 件の `ids` 配列からサニタイズ済み SVG 本体と、検索結果に無い詳細（`avoidFor`・`aliases`・`source`・`sourceType`）を返す。
- 合計上限：1 応答の SVG 合計は 256KB まで。超えた要素は SVG を返さず `PAYLOAD_TOO_LARGE`（「この id だけ再度 get_icon してください」）を要素単位で返す。1 件目は常に返す。
- 一部未発見時は要素単位で `NOT_FOUND` + 近似 ID 候補（`suggestions`、最大 5 件）を返し、全件不在時は `isError: true`。

<details>
<summary>API-002 入出力例（一部未発見を含む一括取得）</summary>

入力：`{ "ids": ["search", "serch"] }`
```json
{
  "results": [
    {
      "id": "search",
      "style": "outline",
      "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\" aria-hidden=\"true\" focusable=\"false\"><path d=\"...\" stroke=\"currentColor\"/></svg>",
      "avoidFor": "設定には使わない（settings）",
      "aliases": ["虫眼鏡", "探す"],
      "source": "自作",
      "sourceType": "web"
    },
    {
      "id": "serch",
      "error": { "code": "NOT_FOUND", "message": "icon not found", "suggestions": ["search"] }
    }
  ]
}
```

</details>

### API-003：`register_icon`
- 概要：SVG とメタデータを検証・サニタイズし、新規登録（`sourceType: "mcp"`）または上書きする。どちらも `needsReview: true` になる。
- ツール説明：「登録前に必ず `search_icons` で類似アイコンが無いか確認し、ユーザーの了承を得てから呼ぶこと。`<style>` 要素は使えないので色や線はプレゼンテーション属性で書き、`outline`/`filled` は `currentColor` を使うこと。」
- 入力：`id`（必須 ケバブケース 1〜80 字）、`svg`（必須 64KB 以内）、`style`（既定 `"custom"`）、`category`（必須 1〜40 字）、`description`（必須 1〜120 字）、`useWhen`（任意 最大 5 件・各 40 字）、`avoidFor`（任意 120 字）、`aliases`（任意 最大 10 件・各 40 字）、`tags`（任意 最大 20 件・各 40 字）、`source`（任意 160 字）、`overwrite`（boolean 既定 `false`）。
- 上書き時の扱い：`overwrite: true` は**全項目置換**（省略項目は既定値に戻る）。`sourceType` と `createdAt` は維持。対象が `needsReview: false`（オーナー確認済み）なら `FORBIDDEN`（D-50）。

<details>
<summary>API-003 レスポンス例（登録成功・警告あり）</summary>

```json
{
  "status": "created",
  "icon": {
    "id": "invoice-check",
    "style": "custom",
    "category": "Finance",
    "svgBytes": 1840,
    "sourceType": "mcp",
    "needsReview": true,
    "updatedAt": "2026-12-14T04:10:00.000Z"
  },
  "warnings": [
    { "code": "new_category", "message": "新しいカテゴリ Finance を作成しました", "existing": ["System", "Navigation"] }
  ]
}
```
上書き時は `"status": "updated"`。既存衝突時は `CONFLICT`（`message` で `overwrite: true` を案内。ただし確認済みなら別 ID での登録を案内）。

</details>

### API-004：`list_categories`
- 概要：登録総数、カテゴリごとの件数・代表 ID（更新日時の新しい順に最大 5 件）、よく使われるタグ（上位 30 件）を返す。引数なし。

### API-005：`delete_icon`
- 概要：指定 `id`（string 必須）のアイコンを削除する。成功時は `{ "deleted": true, "id": "..." }`、不在時は `NOT_FOUND`、確認済みなら `FORBIDDEN`（D-50）。
- ツール説明：「ユーザーが明示的に削除を求めたときだけ呼ぶこと。」

## REST API 詳細

### API-006：`GET /health`
- 概要：認証なしで `200 { "status": "ok", "version": "0.4.0" }` を返す（件数は認証済み API でのみ公開）。Host 検証の対象外。

### API-007：`GET /api/icons`
- クエリ：`q`、`category`、`style`、`sourceType`（`all | mcp | web`）、`needsReview`（`true` で要確認のみ）、`sort`（`updated_desc` 既定 / `id_asc` / `score`。`q` 指定時の既定は `score`）、`limit`（既定 100・最大 200）、`offset`（既定 0）。
- レスポンス：`{ "total": 42, "reviewPending": 3, "categories": [{ "name": "System", "count": 12 }], "icons": [/* svg・全メタデータ含む */] }`。
- `q` 検索は `search_icons` と同じ `SearchEngine` を使う。

### API-008：`POST /api/icons`
- 概要：単体オブジェクト、または `{ "items": [...] }`（最大 50 件、D&D 一括投入用）を受け取り、`sourceType: "web"`・`needsReview: false` で登録する。入力項目は API-003 と同じ（`overwrite` 可。Web からの上書きは確認済み状態でも許可）。
- 一括時は**項目ごとに独立したトランザクション**で処理し、常に `200` で項目別結果を返す（ボディ全体の形式不正のみ `400`）：

  ```json
  { "results": [
      { "index": 0, "status": "created", "id": "arrow-right", "warnings": [] },
      { "index": 1, "status": "error", "id": "logo", "error": { "code": "UNSAFE_SVG", "reason": "style_element", "message": "..." } }
  ] }
  ```

### API-009：`PATCH /api/icons/:id`
- 概要：`expectedUpdatedAt`（必須、一覧取得時の `updatedAt`）と、変更したい項目（`id`, `style`, `category`, `description`, `useWhen`, `avoidFor`, `aliases`, `tags`, `source`, `svg`）を受け取る。
- 楽観ロック：`expectedUpdatedAt` が現在値と異なれば `409 STALE_WRITE`（レスポンスに最新の `icon` を同梱）。
- `svg` 変更時は FR-006 を再実行。`id` 変更時は新 ID の形式検証と重複検査（重複は `CONFLICT`）を行い、タグは `ON UPDATE CASCADE` で追従。内部 ID 付け替えのため SVG も再サニタイズする。
- 成功時は `needsReview: false` にし、更新後の `icon` を返す。

### API-010：`DELETE /api/icons/:id`
- 概要：指定 ID を物理削除し `200 { "deleted": true, "id": "..." }` を返す（不在時 `404 NOT_FOUND`）。

### API-011：`POST /api/auth/login`・`POST /api/auth/logout`
- `login`：`{ "token": "..." }` をタイミングセーフ比較で検証し、`iconkit_session` Cookie（`HttpOnly; SameSite=Strict; Path=/; Max-Age=2592000`、HTTPS 時 `Secure`）を発行。同一 IP の失敗が 1 分 10 回を超えると `429 RATE_LIMITED`（`Retry-After` 付き）。トークン未設定時は `204` で何もしない。
- Cookie 値：`v1.<発行 UNIX 秒>.<base64url(HMAC-SHA256(key=ICONKIT_TOKEN, "iconkit-session:" + 発行 UNIX 秒))>`。検証時は HMAC 一致と 30 日以内を確認する。サーバー側にセッションを持たないため、**`ICONKIT_TOKEN` を変更すると全セッションが無効**になる（全端末強制ログアウトの手段を兼ねる）。
- `logout`：Cookie を `Max-Age=0` で消去する。

### API-012：`POST /api/icons/:id/review`
- 概要：`{ "expectedUpdatedAt": "..." }` を受け取り、内容を変えずに `needsReview: false` にする（`updated_at` は更新しない）。楽観ロック不一致は `409 STALE_WRITE`。

## このドキュメントで決まったこと
- [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md)：MCP 5 ツールの入出力契約（API-001〜005）
- [ADR-014](adr/ADR-014-request-origin-protection.md)：Host / Origin / Content-Type 検証（D-33）
- D-34：HMAC 署名 Cookie（30 日・トークン変更で全失効）
- D-35, D-36, D-37：`needsReview`、楽観ロック `STALE_WRITE`、PATCH での ID 変更
- D-40：`get_icon` 合計 256KB 上限と `svgBytes`
- D-41：登録時の `warnings[]`
