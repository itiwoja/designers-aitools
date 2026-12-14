# 09. API 設計（MCP ツール + REST API）
- プロジェクト：iconkit ／ 版数：v0.3（2026-12-14） ／ インプット：[04_functional_spec.md](04_functional_spec.md)、[08_database.md](08_database.md)

> **3行で**
> 1. AI エージェント向けに `POST /mcp`（Streamable HTTP）で検索・一括取得・登録/更新・カテゴリ一覧・削除の 5 ツールを提供します。
> 2. Web UI 向けに `/health` と `/api/icons*`・`/api/auth/*` の REST API を同じ Hono サーバー上に同居させます。
> 3. `search_icons` は SVG 本体を返さずトークンを抑え、書き込み系はすべてサーバー側 SVG サニタイズを通過します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| Q-01 | 未決 | `GET /api/icons` の既定並び順 | A: 更新日時降順 ／ B: ID 昇順 | A（AI が登録した直後のアイコンをすぐ確認できる） | [API-007](#api-007get-apiicons), [SCR-001](06_ux_design.md#scr-001アセット一覧管理画面) |
| R-01 | リスク | AI がアセット集を使わず絵文字・自作 SVG を使う、または無確認で登録する | — | `API-001`/`API-003` のツール説明に「検索優先・確認後登録」を明記する | [API-001](#api-001search_icons), [API-003](#api-003register_icon) |

## 全体図
```mermaid
sequenceDiagram
  actor A as AI エージェント
  participant M as POST /mcp
  A->>M: search_icons({ query: "検索虫眼鏡" })
  M-->>A: icons（ID・説明・タグ等、SVGなし）
  alt 既存アイコンが見つかった
    A->>M: get_icon({ ids: ["search", "x"] })
    M-->>A: サニタイズ済み SVG 一覧を一括返却
  else 見つからず新規作成（ユーザー確認後）
    A->>M: register_icon({ id, svg, style, category, description, ... })
    M-->>A: サニタイズ・SQLite保存完了
  end
```
見てほしいところ：検索と取得の分離でトークンを抑えつつ、無かったときだけ同じ MCP 接続上で登録・資産化まで完結できます。

## 要点
- [共通仕様](#共通仕様)：ベース URL、認証（Bearer / Cookie）、共通エラー JSON
- [API 一覧](#エンドポイント--ツール一覧)：MCP 5 ツール（`API-001〜005`）+ REST 6 API（`API-006〜011`）
- [MCP ツール詳細](#mcp-ツール詳細)：入出力スキーマと例（折りたたみ）
- [REST API 詳細](#rest-api-詳細)：Web UI 用 CRUD と認証 API

---

## 詳細

## 共通仕様
- ベース URL：`http://<HOST>:<PORT>`（既定 `http://127.0.0.1:3840`）。命名規則は camelCase JSON、日付は ISO 8601 UTC。
- MCP トランスポート：Streamable HTTP（`POST /mcp`、ステートレス JSON-RPC 2.0）。サーバー名 `iconkit`。
- 認証：`ICONKIT_TOKEN` 設定時は `Authorization: Bearer <TOKEN>`（MCP / REST 共通）またはログイン Cookie（REST のみ）が必須。未設定時（`127.0.0.1` 限定）は認証不要。
- 共通エラーフォーマット（MCP は `isError: true` のテキスト JSON、REST は HTTP ステータス付き JSON）：

  ```json
  { "error": { "code": "INVALID_ARGUMENT", "message": "category not found: Foo", "suggestions": ["System", "Navigation"] } }
  ```

<details>
<summary>エラーコード一覧（6 種）</summary>

| code | HTTP | 意味 | 主な発生元 |
|---|---|---|---|
| `INVALID_ARGUMENT` | 400 | 入力値・形式・上限違反 | API-001〜003, API-007〜009 |
| `UNAUTHORIZED` | 401 | トークン欠如・不一致 | 全保護エンドポイント |
| `NOT_FOUND` | 404 | 対象 ID が存在しない | API-002, API-005, API-009, API-010 |
| `CONFLICT` | 409 | 既存 ID あり（`overwrite: false`） | API-003, API-008 |
| `PAYLOAD_TOO_LARGE` | 413 | SVG 64KB（65,536B）超 | API-003, API-008, API-009 |
| `UNSAFE_SVG` | 422 | `<svg>`/`viewBox` 不正または危険要素のみ | API-003, API-008, API-009 |

</details>

## エンドポイント / ツール一覧
| ID | 種別 | 名前 / パス | 概要 | 認証 | 関連FR |
|---|---|---|---|---|---|
| API-001 | MCP Tool | `search_icons` | 日本語複合語・タグで検索（SVG なし） | 設定時 | FR-002 |
| API-002 | MCP Tool | `get_icon` | 複数 ID（1〜20 件）の SVG と詳細を一括取得 | 設定時 | FR-003 |
| API-003 | MCP Tool | `register_icon` | SVG を検証・サニタイズして新規登録／更新 | 設定時 | FR-004 |
| API-004 | MCP Tool | `list_categories` | カテゴリ別件数・代表 ID・上位タグを返す | 設定時 | FR-005 |
| API-005 | MCP Tool | `delete_icon` | 指定 ID のアイコンを削除 | 設定時 | FR-005 |
| API-006 | REST | `GET /health` | 死活確認と総件数 | なし | FR-001 |
| API-007 | REST | `GET /api/icons` | 一覧検索・フィルタ・ページング（SVG 含む） | 設定時 | FR-007 |
| API-008 | REST | `POST /api/icons` | 単体または配列（D&D 一括）の新規登録 | 設定時 | FR-008 |
| API-009 | REST | `PATCH /api/icons/:id` | メタデータ・SVG の部分更新 | 設定時 | FR-008 |
| API-010 | REST | `DELETE /api/icons/:id` | アイコン削除 | 設定時 | FR-008 |
| API-011 | REST | `POST /api/auth/login` / `logout` | Web UI Cookie ログイン・ログアウト | 公開/Cookie | FR-009 |

## MCP ツール詳細

### API-001：`search_icons`
- 概要：`Intl.Segmenter`＋スコア加算で検索し、SVG を除いた候補を返す。ツール説明に「UI にアイコンが必要なら必ず最初に呼び、無ければ絵文字で代用せず別語で再検索するかユーザー確認のうえ `register_icon` を使うこと」を明記する。
- 入力：`query`（string 必須 1〜200 字）、`category`（string 任意）、`style`（`"outline" | "filled" | "custom"` 任意）、`limit`（number 任意 既定 20・1〜50）。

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
      "sourceType": "web",
      "updatedAt": "2026-12-14T04:00:00.000Z"
    }
  ],
  "hint": "使うアイコンの id が決まったら get_icon(ids) で SVG 本体を一括取得してください。"
}
```
0 件時は `icons: []` と `hint: "該当するアイコンがありません。絵文字で代用せず、別語で再検索するか list_categories で確認してください。新しく SVG を用意した場合はユーザー確認のうえ register_icon で登録できます。"` を返す。

</details>

### API-002：`get_icon`
- 概要：1〜20 件の `ids` 配列からサニタイズ済み SVG 本体と全メタデータを一括返却する。一部未発見時は要素単位で `NOT_FOUND` + 近似 ID 候補（`suggestions`）を返し、全件不在時は `isError: true` とする。

<details>
<summary>API-002 入出力例（一部未発見を含む一括取得）</summary>

入力：`{ "ids": ["search", "serch"] }`
```json
{
  "results": [
    {
      "id": "search",
      "style": "outline",
      "category": "System",
      "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\" aria-hidden=\"true\"><path d=\"...\"/></svg>",
      "description": "虫眼鏡。検索・見つける操作に使う",
      "useWhen": ["検索ボタン", "検索入力欄"],
      "avoidFor": "設定には使わない（settings）",
      "aliases": ["虫眼鏡", "探す"],
      "tags": ["find", "magnifier"],
      "source": "自作",
      "sourceType": "web",
      "updatedAt": "2026-12-14T04:00:00.000Z"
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
- 概要：SVG とメタデータを検証・サニタイズし、`sourceType: "mcp"` として新規登録または上書き更新する。ツール説明に「登録前に必ず `search_icons` で類似アイコンの有無を確認すること」を明記する。
- 入力：`id`（必須 ケバブケース）、`svg`（必須 64KB 以内）、`style`（既定 `"custom"`）、`category`（必須）、`description`（必須 120 字以内）、`useWhen`（任意 最大 5 件）、`avoidFor`（任意）、`aliases`（任意 最大 10 件）、`tags`（任意 最大 20 件）、`source`（任意）、`overwrite`（boolean 既定 `false`）。

<details>
<summary>API-003 レスポンス例（登録成功）</summary>

```json
{
  "status": "created",
  "icon": {
    "id": "invoice-check",
    "style": "custom",
    "category": "Finance",
    "sourceType": "mcp",
    "updatedAt": "2026-12-14T04:10:00.000Z"
  }
}
```
`overwrite: true` で既存更新時は `"status": "updated"`。`overwrite: false` で既存衝突時は `CONFLICT` エラー。

</details>

### API-004：`list_categories`
- 概要：登録総数、カテゴリごとの件数・代表 ID（最大 5 件）、よく使われるタグ（上位 30 件）を返す。引数なし。

### API-005：`delete_icon`
- 概要：指定 `id`（string 必須）のアイコンを削除する。成功時は `{ "deleted": true, "id": "..." }`、不在時は `NOT_FOUND`。

## REST API 詳細

### API-006：`GET /health`
- 概要：認証なしで `200 OK` と `{ "status": "ok", "count": 42 }` を返す。

### API-007：`GET /api/icons`
- クエリ：`q`、`category`、`style`、`sourceType`（`all | mcp | web`）、`sort`（`updated_desc` 既定 / `id_asc`、Q-01）、`limit`（既定 100・最大 200）、`offset`（既定 0）。
- レスポンス：`{ "total": 42, "categories": [...], "icons": [/* svg・全メタデータ含む */] }`。

### API-008：`POST /api/icons`
- 概要：単体オブジェクトまたは `{ "items": [...] }`（最大 50 件、D&D 一括投入用）を受け取り、`sourceType: "web"` で検証・サニタイズ・登録する。一括時は項目ごとの結果配列（成功 / `CONFLICT` / `UNSAFE_SVG` 等）を返す（HTTP 207 または 200 集約 JSON）。

### API-009：`PATCH /api/icons/:id`
- 概要：指定 ID の `style`, `category`, `description`, `useWhen`, `avoidFor`, `aliases`, `tags`, `source`, `svg` を部分更新する。`svg` 更新時は FR-006 を再実行する。

### API-010：`DELETE /api/icons/:id`
- 概要：指定 ID を物理削除し `200 { "deleted": true, "id": "..." }` を返す（不在時 `404 NOT_FOUND`）。

### API-011：`POST /api/auth/login`・`POST /api/auth/logout`
- 概要：`login` は `{ "token": "..." }` を検証し `HttpOnly; SameSite=Strict` Cookie を発行（1 分 10 回超の失敗で `429`）。`logout` は Cookie を失効させる。

## このドキュメントで決まったこと
- [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md)：MCP 5 ツールの入出力契約（API-001〜005）
