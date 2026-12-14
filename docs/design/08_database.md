# 08. DB 設計（SQLite）
- プロジェクト：iconkit ／ 版数：v0.3（2026-12-14） ／ インプット：[04_functional_spec.md](04_functional_spec.md)

> **3行で**
> 1. 永続ストアは Node 標準 `node:sqlite`（WAL モード）の単一ファイル `data/iconkit.db` で、初期レコード 0 件から始めます。
> 2. テーブルは `icons`（`TBL-001`）とタグ検索用の `icon_tags`（`TBL-002`）の 2 つのみで、外部キー連動の物理削除を採用します。
> 3. 格納するすべての SVG は登録・更新時にサニタイズと `aria-hidden="true"` 付与を通過した安全な文字列に統一します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-02 | リスク | 不正な SVG による Web UI 上の XSS や DB 肥大化 | — | 保存前にサニタイズ（危険要素/属性除去）、64KB 上限、`viewBox` 検証を実施する | [TBL-001](#tbl-001iconsアイコン本体とメタデータ) |

## 全体図
```mermaid
erDiagram
  TBL_001_icons ||--o{ TBL_002_icon_tags : "1対多 (ON DELETE CASCADE)"
  TBL_001_icons {
    text id PK
    text style
    text category
    text description
    text svg
    text source_type
    text updated_at
  }
  TBL_002_icon_tags {
    text icon_id PK,FK
    text tag PK
  }
```
見てほしいところ：タグを正規化テーブル `icon_tags` に分けることで、タグ別件数集計や絞り込みをインデックス経由で高速に処理できます。

## 要点
- [方針](#方針)：WAL モード・物理削除・UTC ISO 8601・アプリ側 JSON 検証
- [TBL-001 icons](#tbl-001iconsアイコン本体とメタデータ)：SVG 本体と用途メタデータ
- [TBL-002 icon_tags](#tbl-002icon_tagsタグ索引)：複合主キーによる重複排除タグ管理
- [SVG サニタイズ・正規化規則](#svg-サニタイズ正規化規則)：許可/除去ルール

---

## 詳細

## 方針
- DB 種別：SQLite 3（Node.js 標準 `node:sqlite` の `DatabaseSync`）。起動時に `PRAGMA journal_mode = WAL; PRAGMA foreign_keys = ON; PRAGMA synchronous = NORMAL;` を実行。
- 削除方針：個人アセット集のため論理削除は設けず物理削除とする（`ON DELETE CASCADE` でタグも同時削除）。
- 時刻形式：`YYYY-MM-DDTHH:MM:SS.sssZ`（ISO 8601 UTC 文字列）。
- 配列カラム：`use_when_json` / `aliases_json` は SQLite の TEXT として JSON 配列を保存し、書き込み時に `zod` で型・件数・文字数を検証する。

## テーブル一覧
| ID | テーブル名 | 論理名 | 概要 | 関連FR |
|---|---|---|---|---|
| TBL-001 | `icons` | アイコン | SVG 本体とスタイル・カテゴリ・説明・由来・更新日時 | FR-002〜008 |
| TBL-002 | `icon_tags` | アイコンタグ | アイコンに紐づく検索・集計用タグ | FR-002, FR-005, FR-007, FR-008 |

## テーブル定義

### TBL-001：`icons`（アイコン本体とメタデータ）
アセット集の 1 アイコンを表す中核テーブル。主なカラム：`id`, `style`, `category`, `description`, `svg`, `source_type`, `updated_at`。

<details>
<summary>TBL-001 icons のカラム定義（11 列）</summary>

| カラム | 型 | NULL | デフォルト | キー | 説明 |
|---|---|---|---|---|---|
| `id` | TEXT | NO | — | PK | ケバブケースの一意識別子（1〜80 文字） |
| `style` | TEXT | NO | `'custom'` | — | `'outline'` \| `'filled'` \| `'custom'` |
| `category` | TEXT | NO | — | IDX | カテゴリ名（1〜40 文字、例：`System`） |
| `description` | TEXT | NO | — | — | 用途と見た目の説明（1〜120 文字） |
| `use_when_json` | TEXT | NO | `'[]'` | — | 使う場面の配列（最大 5 件・各 40 字以内） |
| `avoid_for` | TEXT | YES | NULL | — | 使わない場面・代替 ID の注意書き（120 字以内） |
| `aliases_json` | TEXT | NO | `'[]'` | — | 別名配列（最大 10 件・各 40 字以内） |
| `svg` | TEXT | NO | — | — | サニタイズ済み `<svg>` 文字列（最大 65,536B） |
| `source` | TEXT | YES | NULL | — | 出典メモ（160 字以内） |
| `source_type` | TEXT | NO | `'web'` | IDX | `'mcp'` \| `'web'` |
| `created_at` | TEXT | NO | — | — | 作成日時（ISO 8601 UTC） |
| `updated_at` | TEXT | NO | — | IDX | 更新日時（ISO 8601 UTC） |

</details>

- インデックス：`idx_icons_category(category)`、`idx_icons_updated_at(updated_at DESC)`、`idx_icons_source_type(source_type)`
- 制約：`CHECK (style IN ('outline', 'filled', 'custom'))`、`CHECK (source_type IN ('mcp', 'web'))`
- 想定レコード数：初期 0 件 → 運用時 100〜1,000 件（NFR-004 上限目安 5,000 件）

### TBL-002：`icon_tags`（タグ索引）
検索重み付けとタグ集計に使う正規化テーブル。主なカラム：`icon_id`, `tag`。

<details>
<summary>TBL-002 icon_tags のカラム定義（2 列）</summary>

| カラム | 型 | NULL | デフォルト | キー | 説明 |
|---|---|---|---|---|---|
| `icon_id` | TEXT | NO | — | PK, FK | `icons(id)` への外部キー（CASCADE 削除） |
| `tag` | TEXT | NO | — | PK, IDX | 小文字・トリム済みタグ文字列（1〜40 文字） |

</details>

- インデックス：`idx_icon_tags_tag(tag)`
- 制約：1 アイコンあたり最大 20 タグまで（アプリ層 `zod` で検証）

## DDL

<details>
<summary>SQLite DDL（schema.sql）</summary>

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS icons (
  id TEXT PRIMARY KEY,
  style TEXT NOT NULL CHECK (style IN ('outline', 'filled', 'custom')),
  category TEXT NOT NULL,
  description TEXT NOT NULL,
  use_when_json TEXT NOT NULL DEFAULT '[]',
  avoid_for TEXT,
  aliases_json TEXT NOT NULL DEFAULT '[]',
  svg TEXT NOT NULL,
  source TEXT,
  source_type TEXT NOT NULL CHECK (source_type IN ('mcp', 'web')),
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_icons_category ON icons(category);
CREATE INDEX IF NOT EXISTS idx_icons_updated_at ON icons(updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_icons_source_type ON icons(source_type);

CREATE TABLE IF NOT EXISTS icon_tags (
  icon_id TEXT NOT NULL,
  tag TEXT NOT NULL,
  PRIMARY KEY (icon_id, tag),
  FOREIGN KEY (icon_id) REFERENCES icons(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_icon_tags_tag ON icon_tags(tag);
```

</details>

## SVG サニタイズ・正規化規則
- 拒否条件（`PAYLOAD_TOO_LARGE` / `UNSAFE_SVG`）：UTF-8 バイト長 65,536B 超、単一ルート `<svg>` でない、`viewBox` が無い（数値の `width`/`height` から自動生成できない）、または危険要素除去後に空。
- 除去対象要素：`<script>`, `<foreignObject>`, `<iframe>`, `<object>`, `<embed>`, `<link>`, `<meta>`, `<base>`。
- 除去対象属性：すべての `on*` イベント属性、`style` 内や `<style>` 内の `@import`・`expression(`・`url(http...)`・`javascript:`、外部 URL や `javascript:` / `data:text/html` を指す `href` / `xlink:href`。
- 正規化：ルート `<svg>` に `aria-hidden="true"` が無ければ追加し、XML 宣言とコメント・連続空白行を除去して保存する。

## データ保持・削除ポリシー
- DB ファイル `data/iconkit.db` は `.gitignore` 対象とし、実行環境の永続ディレクトリに配置する。
- バックアップは稼働中でも `sqlite3 data/iconkit.db "VACUUM INTO 'backup.db'"` で整合性の取れた単一スナップショットを作成できる。

## このドキュメントで決まったこと
- [ADR-012](adr/ADR-012-sqlite-single-file-storage.md)：`node:sqlite` WAL モード単一ファイル採用（TBL-001, TBL-002）
- D-27：SVG サニタイズ・正規化規則
