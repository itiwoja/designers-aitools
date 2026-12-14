# 08. DB 設計（SQLite）
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：[04_functional_spec.md](04_functional_spec.md)

> **3行で**
> 1. 永続ストアは Node 標準 `node:sqlite`（WAL モード）の単一ファイル `data/iconkit.db` で、初期レコード 0 件から始め、24 時間ごとに自動バックアップします。
> 2. テーブルは `icons`（`TBL-001`）とタグ検索用の `icon_tags`（`TBL-002`）の 2 つで、作成経路（`source_type`）と要確認フラグ（`needs_review`）を分けて持ちます。
> 3. 格納する SVG は構文木＋許可リスト方式のサニタイズ（内部 ID 付け替え・`<style>` 拒否を含む）を通過した文字列に統一します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-02 | リスク | 不正な SVG による Web UI 上の XSS、スタイル・ID 衝突、DB 肥大化 | — | 許可リスト方式サニタイズ（[ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)）、64KB 上限、厳格な CSP | [TBL-001](#tbl-001iconsアイコン本体とメタデータ) |

## 全体図
```mermaid
erDiagram
  TBL_001_icons ||--o{ TBL_002_icon_tags : "1対多 (ON DELETE/UPDATE CASCADE)"
  TBL_001_icons {
    text id PK
    text style
    text category
    text description
    text svg
    integer svg_bytes
    text source_type
    integer needs_review
    text updated_at
  }
  TBL_002_icon_tags {
    text icon_id PK,FK
    text tag PK
  }
```
見てほしいところ：`source_type`（誰が作ったか・不変）と `needs_review`（オーナーが確認済みか・可変）を分けたので、「AI が作って未確認のもの」を正確に絞り込めます。

## 要点
- [方針](#方針)：WAL・物理削除＋自動バックアップ・`user_version` によるマイグレーション
- [TBL-001 icons](#tbl-001iconsアイコン本体とメタデータ)：SVG 本体・用途メタデータ・確認状態
- [TBL-002 icon_tags](#tbl-002icon_tagsタグ索引)：複合主キーによる重複排除タグ管理
- [SVG サニタイズ・正規化規則](#svg-サニタイズ正規化規則)：許可リストと書き換え規則

---

## 詳細

## 方針
- DB 種別：SQLite 3（Node.js 標準 `node:sqlite` の `DatabaseSync`）。起動時に `PRAGMA journal_mode = WAL; PRAGMA foreign_keys = ON; PRAGMA synchronous = NORMAL; PRAGMA busy_timeout = 3000;` を実行。
- 書き込みは 1 プロセス内で同期 API（`DatabaseSync`）を使うため直列化される。複数行に跨る書き込みは必ず `BEGIN IMMEDIATE … COMMIT` で囲む。
- 削除方針：物理削除（`ON DELETE CASCADE` でタグも同時削除）。誤削除からの復旧は[自動バックアップ](#データ保持バックアップ)で行う。
- 時刻形式：`YYYY-MM-DDTHH:MM:SS.sssZ`（ISO 8601 UTC 文字列）。同一ミリ秒の連続更新でも楽観ロック（FR-008）が効くよう、更新時は `max(now, 旧 updated_at + 1ms)` を採用する。
- 配列カラム：`use_when_json` / `aliases_json` は TEXT に JSON 配列を保存し、書き込み時に `zod` で型・件数・文字数を検証する。
- 文字列正規化：`category`・`tags`・`aliases` は保存前に NFKC 正規化＋前後空白除去。`tags` はさらに小文字化。`category` は大文字小文字を区別せず既存カテゴリと照合し、一致すれば既存の表記を採用する。
- マイグレーション：`PRAGMA user_version` でスキーマ版数を管理し、起動時に未適用の番号付きマイグレーション（`src/db/migrations/NNN_*.sql`）を順にトランザクション内で適用する。v0.4 時点は `user_version = 1`。

## テーブル一覧
| ID | テーブル名 | 論理名 | 概要 | 関連FR |
|---|---|---|---|---|
| TBL-001 | `icons` | アイコン | SVG 本体とスタイル・カテゴリ・説明・由来・確認状態・日時 | FR-002〜008 |
| TBL-002 | `icon_tags` | アイコンタグ | アイコンに紐づく検索・集計用タグ | FR-002, FR-005, FR-007, FR-008 |

## テーブル定義

### TBL-001：`icons`（アイコン本体とメタデータ）
アセット集の 1 アイコンを表す中核テーブル。主なカラム：`id`, `style`, `category`, `description`, `svg`, `source_type`, `needs_review`, `updated_at`。

<details>
<summary>TBL-001 icons のカラム定義（14 列）</summary>

| カラム | 型 | NULL | デフォルト | キー | 説明 |
|---|---|---|---|---|---|
| `id` | TEXT | NO | — | PK | ケバブケースの一意識別子（1〜80 文字、`^[a-z0-9]+(-[a-z0-9]+)*$`）。PATCH で変更可（タグは `ON UPDATE CASCADE`） |
| `style` | TEXT | NO | — | — | `'outline'` \| `'filled'` \| `'custom'`（未指定時はアプリ層で `'custom'`） |
| `category` | TEXT | NO | — | IDX | カテゴリ名（1〜40 文字、例：`System`）。大文字小文字無視で既存表記に寄せる |
| `description` | TEXT | NO | — | — | 用途と見た目の説明（1〜120 文字） |
| `use_when_json` | TEXT | NO | `'[]'` | — | 使う場面の配列（最大 5 件・各 40 字以内） |
| `avoid_for` | TEXT | YES | NULL | — | 使わない場面・代替 ID の注意書き（120 字以内） |
| `aliases_json` | TEXT | NO | `'[]'` | — | 別名配列（最大 10 件・各 40 字以内） |
| `svg` | TEXT | NO | — | — | サニタイズ済み `<svg>` 文字列（最大 65,536B） |
| `svg_bytes` | INTEGER | NO | — | — | `svg` の UTF-8 バイト長（検索結果に載せ、AI が取得前にサイズを判断できるようにする） |
| `source` | TEXT | YES | NULL | — | 出典メモ（160 字以内） |
| `source_type` | TEXT | NO | — | IDX | 作成経路 `'mcp'` \| `'web'`。**作成時に確定し以後変更しない** |
| `needs_review` | INTEGER | NO | `0` | IDX | 要確認フラグ。MCP による作成・上書きで `1`、Web UI での作成・更新・「確認済みにする」で `0` |
| `created_at` | TEXT | NO | — | — | 作成日時（ISO 8601 UTC） |
| `updated_at` | TEXT | NO | — | IDX | 更新日時（ISO 8601 UTC）。楽観ロックのバージョンとしても使う |

</details>

- インデックス：`idx_icons_category(category COLLATE NOCASE)`、`idx_icons_updated_at(updated_at DESC)`、`idx_icons_source_type(source_type)`、`idx_icons_needs_review(needs_review)`
- 制約：`CHECK` で `style`・`source_type`・`needs_review`・`svg_bytes` 上限を DB 側でも保証（下記 DDL）
- 想定レコード数：初期 0 件 → 運用時 100〜1,000 件（NFR-004 上限目安 5,000 件）

### TBL-002：`icon_tags`（タグ索引）
検索重み付けとタグ集計に使う正規化テーブル。主なカラム：`icon_id`, `tag`。

<details>
<summary>TBL-002 icon_tags のカラム定義（2 列）</summary>

| カラム | 型 | NULL | デフォルト | キー | 説明 |
|---|---|---|---|---|---|
| `icon_id` | TEXT | NO | — | PK, FK | `icons(id)` への外部キー（削除・ID 変更とも CASCADE） |
| `tag` | TEXT | NO | — | PK, IDX | NFKC・小文字・トリム済みタグ文字列（1〜40 文字） |

</details>

- インデックス：`idx_icon_tags_tag(tag)`
- 制約：1 アイコンあたり最大 20 タグまで（アプリ層 `zod` で検証）。更新時は該当アイコンのタグを全削除→再挿入する。

## DDL

<details>
<summary>SQLite DDL（src/db/migrations/001_init.sql）</summary>

```sql
CREATE TABLE icons (
  id            TEXT PRIMARY KEY,
  style         TEXT NOT NULL CHECK (style IN ('outline', 'filled', 'custom')),
  category      TEXT NOT NULL,
  description   TEXT NOT NULL,
  use_when_json TEXT NOT NULL DEFAULT '[]',
  avoid_for     TEXT,
  aliases_json  TEXT NOT NULL DEFAULT '[]',
  svg           TEXT NOT NULL,
  svg_bytes     INTEGER NOT NULL CHECK (svg_bytes BETWEEN 1 AND 65536),
  source        TEXT,
  source_type   TEXT NOT NULL CHECK (source_type IN ('mcp', 'web')),
  needs_review  INTEGER NOT NULL DEFAULT 0 CHECK (needs_review IN (0, 1)),
  created_at    TEXT NOT NULL,
  updated_at    TEXT NOT NULL
) STRICT;

CREATE INDEX idx_icons_category     ON icons(category COLLATE NOCASE);
CREATE INDEX idx_icons_updated_at   ON icons(updated_at DESC);
CREATE INDEX idx_icons_source_type  ON icons(source_type);
CREATE INDEX idx_icons_needs_review ON icons(needs_review);

CREATE TABLE icon_tags (
  icon_id TEXT NOT NULL,
  tag     TEXT NOT NULL,
  PRIMARY KEY (icon_id, tag),
  FOREIGN KEY (icon_id) REFERENCES icons(id) ON DELETE CASCADE ON UPDATE CASCADE
) STRICT, WITHOUT ROWID;

CREATE INDEX idx_icon_tags_tag ON icon_tags(tag);

PRAGMA user_version = 1;
```

`PRAGMA journal_mode` 等の接続設定はマイグレーションではなく接続時に毎回実行する（[方針](#方針)）。

</details>

## SVG サニタイズ・正規化規則
[ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md) に基づき、`htmlparser2`（`xmlMode: true`）で構文木にしてから次の順に処理する。**ここに無いものはすべて除去**する。

1. **サイズ検査**：入力の UTF-8 バイト長が 65,536B 超 → `PAYLOAD_TOO_LARGE`。
2. **構文検査**：XML 宣言・コメント・`<!DOCTYPE>`・処理命令を捨てたあと、ルートが単一の `<svg>` でなければ `UNSAFE_SVG`（理由 `not_svg`）。`<!DOCTYPE>` 内のエンティティ定義は展開しない。
3. **拒否条件**：`<style>` 要素を含む → `UNSAFE_SVG`（理由 `style_element`、「プレゼンテーション属性に変換してください」）。
4. **許可要素**（これ以外は子孫ごと除去）：
   `svg, g, defs, symbol, use, title, desc, path, rect, circle, ellipse, line, polyline, polygon, linearGradient, radialGradient, stop, clipPath, mask, pattern, filter, feGaussianBlur, feOffset, feBlend, feColorMatrix, feComposite, feFlood, feMerge, feMergeNode, text, tspan`
5. **許可属性**（これ以外は除去。`on*`・`xmlns:*` 以外の名前空間属性も除去）：
   - 構造・幾何：`id, class, viewBox, xmlns, x, y, x1, y1, x2, y2, cx, cy, r, rx, ry, width, height, d, points, transform, preserveAspectRatio, offset, pathLength`
   - 描画：`fill, fill-rule, fill-opacity, stroke, stroke-width, stroke-linecap, stroke-linejoin, stroke-miterlimit, stroke-dasharray, stroke-dashoffset, stroke-opacity, opacity, color, stop-color, stop-opacity, clip-path, clip-rule, mask, filter, visibility, display, vector-effect, shape-rendering`
   - グラデーション・フィルタ：`gradientUnits, gradientTransform, spreadMethod, fx, fy, fr, patternUnits, patternContentUnits, patternTransform, clipPathUnits, maskUnits, maskContentUnits, filterUnits, primitiveUnits, in, in2, result, stdDeviation, dx, dy, mode, operator, k1, k2, k3, k4, type, values, flood-color, flood-opacity`
   - テキスト：`font-family, font-size, font-weight, text-anchor, dominant-baseline, letter-spacing`
   - 参照：`href` / `xlink:href` は**値が `#` で始まる内部参照のみ**許可（`<use>` と グラデーション系のみ）。
   - `style` 属性：`;` で分割し、プロパティ名が上の描画属性名と一致し、値に `url(` を含まない（または `url(#…)` のみ）宣言だけ残す。
   - `fill` / `stroke` / `clip-path` / `mask` / `filter` の値に含まれる `url(...)` は `url(#…)` のみ許可。
6. **内部 ID の付け替え**：すべての `id` を `<アイコンID>__<元ID>` に変更し、同じ SVG 内の `url(#元ID)`・`href="#元ID"` を同時に書き換える。参照先が存在しない参照は属性ごと除去する。
7. **ルート正規化**：`viewBox` が無く数値の `width`/`height` があれば `0 0 w h` を補完（補完できなければ `UNSAFE_SVG`、理由 `no_viewbox`）。その後ルートの `width`/`height` を除去し、`aria-hidden="true"`・`focusable="false"` を付与、`xmlns="http://www.w3.org/2000/svg"` を保証する。
8. **空チェック**：描画要素（`path` 等の図形・`use`・`text`）が 1 つも残らなければ `UNSAFE_SVG`（理由 `empty`）。
9. **出力**：`dom-serializer`（`xmlMode: true`）で再シリアライズし、要素間の空白のみのテキストを除去する。出力バイト長を `svg_bytes` に保存する。

### 警告（登録は成功させ、`warnings[]` で返す）
| コード | 条件 | 意図 |
|---|---|---|
| `hardcoded_color` | `style` が `outline` / `filled` なのに `fill`/`stroke` に `currentColor`・`none` 以外の色がある | 文字色追従できないアイコンの混入を知らせる |
| `removed_content` | 手順 4〜6 で要素・属性を 1 つ以上除去した | 見た目が変わった可能性を知らせる |
| `large_svg` | 出力が 16KB 超 | AI のコンテキスト消費を意識させる |
| `new_category` | 既存に無いカテゴリを作成した（既存カテゴリ一覧を添える） | カテゴリの表記ゆれ・乱立を防ぐ |

## データ保持・バックアップ
- DB ファイル `data/iconkit.db` は `.gitignore` 対象とし、実行環境の永続ディレクトリに配置する。
- **自動バックアップ**：起動時と以後 24 時間ごとに `VACUUM INTO '<ICONKIT_BACKUP_DIR>/iconkit-YYYYMMDD-HHmmss.db'` を実行し、新しい順に `ICONKIT_BACKUP_KEEP`（既定 14）世代を残して古いものを削除する。前回バックアップ以降に書き込みが無ければスキップする。
- 復旧手順：サービス停止 → バックアップファイルを `data/iconkit.db` に上書き（`-wal`/`-shm` は削除）→ 起動。

## このドキュメントで決まったこと
- [ADR-012](adr/ADR-012-sqlite-single-file-storage.md)：`node:sqlite` WAL モード単一ファイル採用（TBL-001, TBL-002）
- [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)：構文木＋許可リスト方式のサニタイズ、内部 ID 付け替え、`<style>` 拒否（D-30〜D-32）
- D-35：`source_type`（作成経路・不変）と `needs_review`（要確認）の分離
- D-37：ID 変更を `ON UPDATE CASCADE` で許可
- D-38：自動バックアップ（24 時間ごと・14 世代）
- D-44：`PRAGMA user_version` によるマイグレーション
