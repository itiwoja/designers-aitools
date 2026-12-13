# 08. データ設計（ファイル形式）
- プロジェクト：iconkit ／ 版数：v0.1（2026-12-13） ／ インプット：[04_functional_spec.md](04_functional_spec.md)

> **3行で**
> 1. データベースは使わず、JSON / JSONL と SVG ファイルで持ちます（D-12）。
> 2. 中心は `catalog.jsonl`（1 行 1 アイコン）です。MCP はこれだけを読みます。
> 3. 管理者が手を入れるのは `selection.json`（選択）と `descriptions.json`（説明）の 2 つです。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| Q-01 | 未決 | 説明文の言語 | A: 日本語のみ ／ B: 日本語＋英語 | A（`descriptionEn` は省略可の欄として型に用意しておく） | TBL-003 |

## 全体図
```mermaid
erDiagram
  TBL_004_selection ||--o{ TBL_002_candidate : 名前で参照
  TBL_003_descriptions ||--o{ TBL_001_catalog : IDで参照
  TBL_002_candidate ||--o{ TBL_001_catalog : 選ばれたものだけ収録
  TBL_006_lock ||--|| TBL_002_candidate : 取り込み版を固定
  TBL_001_catalog ||--o{ TBL_005_skill : 一覧を生成
```
見てほしいところ：左の `selection` と `descriptions` が入力、右の `catalog` と `SKILL.md` が成果物です。

## 要点
- [TBL-001](#tbl-001catalogjsonl)：MCP が読む唯一のファイル
- [TBL-003](#tbl-003descriptionsjson)：AI の選択精度を左右する説明
- [TBL-004](#tbl-004selectionjson)：ギャラリーから書き出す選択
- [命名規則](#方針)：ID は `tabler.search`、ファイルはケバブケース

---

## 詳細

## 方針
- DB 種別：なし。テキストファイルのみ。文字コードは UTF-8、改行は LF。
- 命名規則：アイコン名は取り込み元のケバブケース（`brand-github`）。ID は `<セット>.<名前>`。JSON のキーは camelCase。
- ID 方式：`tabler.search`。名前は取り込み元のものをその使い、付け足さない。
- バリアント：`outline` / `filled` の 2 値。ID には含めない（D-08）。
- タイムゾーン：`iconkit.lock.json` の取得日時は ISO 8601（UTC）。

## ファイル一覧
| ID | ファイル | 論理名 | 概要 | 関連FR | 管理者編集 |
|---|---|---|---|---|---|
| TBL-001 | `dist/catalog.jsonl` | カタログ | 収録アイコンの全メタデータ。1 行 1 アイコン | FR-004, FR-006〜008 | ×（ビルドが生成） |
| TBL-002 | `candidates/tabler/icons.json` | 候補メタデータ | 取り込み元が提供する名前・カテゴリ・タグ・スタイル一覧 | FR-001, FR-002 | × |
| TBL-003 | `curated/descriptions.json` | 説明メタデータ | ID ごとの説明・使う場面・使わない場面・別名 | FR-005 | ○ |
| TBL-004 | `curated/selection.json` | 選択 | 収録するアイコン名とバリアントの一覧 | FR-003, FR-004 | ○（エクスポートで置換） |
| TBL-005 | `dist/skill/SKILL.md` | スキル文書 | CLI（`search` / `get`）の使い方と「無ければ自作せず報告する」旨。全件一覧は置かない | FR-010, FR-012 | × |
| TBL-006 | `iconkit.lock.json` | 取り込み記録 | セット名・版・ライセンス・取得日時 | FR-001, FR-011 | × |

## ファイル定義
### TBL-001：catalog.jsonl（カタログ）
MCP サーバーが起動時に読み込む。各行は次のオブジェクト。

<details>
<summary>項目定義（11 項目）</summary>

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| id | string | ○ | `tabler.search` |
| set | string | ○ | `tabler` |
| name | string | ○ | 取り込み元の名前（ケバブケース） |
| variants | string[] | ○ | 存在するバリアント。例: `["outline","filled"]` |
| reactName | string | ○ | `@tabler/icons-react` のコンポーネント名。例: `IconSearch` |
| category | string | ○ | 取り込み元のカテゴリ。例: `System` |
| tags | string[] | ○ | 取り込み元のタグ（英語）。検索にのみ使い、応答には出さない |
| description | string | ○ | 日本語の説明。80 文字以内（NFR-003） |
| useWhen | string[] | ○ | 使う場面。各 30 文字以内、3 件まで |
| avoidFor | string | × | 使わない場面と代わりに使う ID |
| aliases | string[] | × | 検索用の別名（日本語を含む） |
| license | string | ○ | `MIT` |

</details>

- 想定レコード数：300〜800 行（REQ の KPI）。上限 5,000（NFR-004）。
- 例（1 行）:

  ```json
  {"id":"tabler.search","set":"tabler","name":"search","variants":["outline","filled"],"reactName":"IconSearch","category":"System","tags":["find","magnifier"],"description":"虫眼鏡。検索・見つける操作に使う","useWhen":["検索ボタン","検索フィールドの先頭"],"avoidFor":"設定には使わない（tabler.settings）","aliases":["検索","虫眼鏡","探す"],"license":"MIT"}
  ```

### TBL-002：icons.json（候補メタデータ）
取り込み元（`@tabler/icons`）が `icons.json` として提供するものをそのまま使う。

<details>
<summary>項目定義（4 項目）</summary>

| 項目 | 型 | 説明 |
|---|---|---|
| name | string | キー兼名前（ケバブケース） |
| category | string | カテゴリ名 |
| tags | string[] | 英語のキーワード |
| styles | object | `outline` / `filled` の有無と版 |

</details>

- 想定レコード数：約 5,600（うち filled は約 1,400）。
- SVG は `icons/outline/<名前>.svg`、`icons/filled/<名前>.svg` に置かれる。

### TBL-003：descriptions.json（説明メタデータ）
管理者が編集する。キーはアイコン ID。

<details>
<summary>項目定義（5 項目）</summary>

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| description | string | ○ | 日本語の説明。80 文字以内 |
| useWhen | string[] | ○ | 使う場面。3 件まで |
| avoidFor | string | × | 使わない場面 |
| aliases | string[] | × | 別名 |
| descriptionEn | string | × | 英語の説明。v0.1 では未使用（Q-01） |

</details>

- 例:

  ```json
  {
    "tabler.search": {
      "description": "虫眼鏡。検索・見つける操作に使う",
      "useWhen": ["検索ボタン", "検索フィールドの先頭"],
      "avoidFor": "設定には使わない（tabler.settings）",
      "aliases": ["検索", "虫眼鏡", "探す"]
    }
  }
  ```

- ビルド時、`confirmed` フラグは持たせず、未確認の ID は標準出力に列挙するだけとする（FR-005）。

### TBL-004：selection.json（選択）
ギャラリーのエクスポートが生成し、管理者が `curated/` に置く。

<details>
<summary>項目定義（3 項目）</summary>

| 項目 | 型 | 説明 |
|---|---|---|
| set | string | `tabler` |
| version | string | エクスポート時の取り込み版（TBL-006 と同じ値） |
| icons | object | キーは名前、値は選んだバリアントの配列。例: `"search": ["outline","filled"]` |

</details>

- 例:

  ```json
  { "set": "tabler", "version": "3.58.0", "icons": { "search": ["outline", "filled"], "settings": ["outline"] } }
  ```

### TBL-005：SKILL.md（スキル文書）
- 先頭部：アイコンは `iconkit search` → `iconkit get` で探して取得すること、無い場合は自作せず報告する旨（FR-010、R-01）。
- 中程：`search` と `get` の書式（引数・既定値・出力 JSON の読み方）。
- 末尾：カテゴリ名と件数の一覧。収録アイコンの全件一覧は置かない。

### TBL-006：iconkit.lock.json（取り込み記録）

<details>
<summary>項目定義（4 項目）</summary>

| 項目 | 型 | 説明 |
|---|---|---|
| set | string | `tabler` |
| version | string | 取得した版 |
| license | string | `MIT` |
| fetchedAt | string | 取得日時（ISO 8601） |

</details>

## SVG ファイルの規則
- 格納先：`dist/icons/tabler/<名前>/<バリアント>.svg`。
- 正規化：`class` 属性を除く。`<title>`（名前）と `aria-label`（説明）を入れる。`stroke="currentColor"`・`width="24"`・`viewBox` は保つ。
- 文字コード UTF-8、末尾改行あり。

## データ保持・削除ポリシー
- `candidates/` は `.gitignore` に入れ、`iconkit import` で再現する。
- `dist/` は npm パッケージに同梱し、リポジトリでは管理しない。
- `curated/` と `iconkit.lock.json` はリポジトリで管理する。
