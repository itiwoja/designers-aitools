# 09. MCP ツール定義
- プロジェクト：iconkit ／ 版数：v0.1（2026-12-13） ／ インプット：[04_functional_spec.md](04_functional_spec.md)、[08_database.md](08_database.md)

> **3行で**
> 1. ツールは `search_icons`、`get_icon`、`list_categories` の 3 つです。
> 2. どのツールも SVG を既定で返しません。SVG は `get_icon` で形式 `svg` を指定したときだけです。
> 3. トランスポートは stdio のみです。認証はありません。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-01 | リスク | AI が `get_icon` を呼ばずに検索結果だけで SVG を想像して書く | — | `search_icons` の説明文に「コードを書く前に必ず `get_icon` を呼ぶ」と明記する | API-001 |

## 全体図
```mermaid
sequenceDiagram
  actor A as AI エージェント
  participant M as iconkit MCP
  A->>M: tools/list
  M-->>A: search_icons / get_icon / list_categories
  A->>M: search_icons(query)
  M-->>A: ID・説明の一覧（SVG なし）
  A->>M: get_icon(id, format)
  M-->>A: import 文 または SVG
```
見てほしいところ：検索と取得の 2 段になっているのは、SVG を検索結果に混ぜないためです（ADR-003）。

## 要点
- [共通仕様](#共通仕様)：トランスポート・エラー形式
- [API-001](#api-001search_icons)：検索。既定 20 件、SVG なし
- [API-002](#api-002get_icon)：取得。`react` / `svg` / `html`
- [API-003](#api-003list_categories)：カテゴリと件数

---

## 詳細

## 共通仕様
- プロトコル：MCP（JSON-RPC 2.0）。トランスポートは stdio。
- サーバー名 `iconkit`。バージョンはパッケージの `package.json` に従う。
- 認証：なし（NFR-005）。
- 入出力の JSON のキーは camelCase。日付は ISO 8601（UTC）。
- ページネーション：なし。`limit` による上限のみ。
- 共通エラー形式（MCP の tool result で `isError: true` とし、text に次の JSON を入れる）:

  ```json
  { "error": { "code": "NOT_FOUND", "message": "icon not found: tabler.serch", "suggestions": ["tabler.search"] } }
  ```

- エラーコード一覧:

  | code | 意味 | 出るツール |
  |---|---|---|
  | INVALID_ARGUMENT | 引数が空・不正 | API-001, API-002 |
  | NOT_FOUND | ID・バリアントが存在しない | API-002 |

## ツール一覧
| ID | ツール名 | 概要 | 認証 | 関連FR/SCR |
|---|---|---|---|---|
| API-001 | `search_icons` | 用途の語でアイコンを探し、ID と説明の一覧を返す | なし | FR-006 |
| API-002 | `get_icon` | ID から import 文・SVG・使い方を返す | なし | FR-007 |
| API-003 | `list_categories` | カテゴリと件数、代表的な ID を返す | なし | FR-008 |

## ツール詳細
### API-001：search_icons
- 概要：クエリに合うアイコンを SVG なしで返す。AI はこの結果から ID を選び、API-002 でコードを得る。
- 認証・権限：なし
- 入力スキーマ:

  | フィールド | 型 | 必須 | 説明 |
  |---|---|---|---|
  | query | string | ○ | 用途の語。空白区切りで複数可（すべてに一致するものだけ返す）。日本語・英語 |
  | category | string | × | カテゴリ名（例: `System`）。API-003 で確認できる |
  | limit | number | × | 既定 20。1〜50 |

- レスポンス（成功）:

  ```json
  {
    "query": "検索",
    "total": 3,
    "icons": [
      {
        "id": "tabler.search",
        "name": "search",
        "variants": ["outline", "filled"],
        "category": "System",
        "description": "虫眼鏡。検索・見つける操作に使う",
        "useWhen": ["検索ボタン", "検索フィールドの先頭"]
      }
    ],
    "hint": "コードを書く前に get_icon(id) を呼んでください"
  }
  ```

- レスポンス（0 件）: `icons: []` と、`hint` に「`list_categories` でカテゴリを確認するか、英語名で再検索してください」
- エラー:

  | code | 条件 |
  |---|---|
  | INVALID_ARGUMENT | `query` が空か空白のみ |
  | INVALID_ARGUMENT | `category` が存在しない（`suggestions` に存在するカテゴリ） |

- 副作用：なし
- ツール説明文（エージェントに見えるもの）の要点：アイコンが必要なとき必ずこのツールで探すこと。結果に SVG は含まれないため、選んだら `get_icon` を呼ぶこと。該当が無ければ絵文字や自作 SVG で代用せず、その旨を報告すること。

### API-002：get_icon
- 概要：ID から、プロジェクトで使う参照コードまたは SVG 本体を返す。
- 認証・権限：なし
- 入力スキーマ:

  | フィールド | 型 | 必須 | 説明 |
  |---|---|---|---|
  | id | string | ○ | `tabler.search` |
  | variant | string | × | `outline`（既定）または `filled` |
  | format | string | × | `react`（既定）／ `svg` / `html` |

- レスポンス（成功・`react`）:

  ```json
  {
    "id": "tabler.search",
    "variant": "outline",
    "import": "import { IconSearch } from \"@tabler/icons-react\";",
    "usage": "<IconSearch size={20} stroke={2} color=\"currentColor\" />",
    "requires": "@tabler/icons-react",
    "description": "虫眼鏡。検索・見つける操作に使う",
    "avoidFor": "設定には使わない（tabler.settings）",
    "license": "MIT"
  }
  ```

- レスポンス（成功・`svg`）: `svg` に正規化済み SVG 本体（`class` なし、`aria-label` あり）。
- レスポンス（成功・`html`）: `html` に `<img src="node_modules/iconkit/dist/icons/tabler/search/outline.svg" alt="検索">` の例と、SVG のコピー先の説明。
- エラー:

  | code | 条件 | suggestions |
  |---|---|---|
  | NOT_FOUND | ID が存在しない | 名前が近い ID（最大 5 件） |
  | NOT_FOUND | バリアントが存在しない | 存在するバリアント |
  | INVALID_ARGUMENT | `format` が 3 値以外 | なし |

- 副作用：なし

### API-003：list_categories
- 概要：カタログのカテゴリと件数を返す。検索語に迷ったときに使う。
- 認証・権限：なし
- 入力スキーマ:なし
- レスポンス（成功）:

  ```json
  {
    "total": 612,
    "categories": [
      { "name": "System", "count": 80, "examples": ["tabler.search", "tabler.settings"] }
    ]
  }
  ```

- エラー:なし
- 副作用：なし
