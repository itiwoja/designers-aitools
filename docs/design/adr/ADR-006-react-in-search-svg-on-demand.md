# ADR-006：`search_icons` に React 名を同梱して 1 回で完結させ、SVG は一括遅延取得にする
- 状態：置き換え済み（→ [ADR-011](ADR-011-svg-first-read-write-mcp.md)） ／ 日付：2026-12-14 ／ 決定者：ユーザー（レビュー反映）
- 影響する ID：REQ-003, REQ-010, FR-006, FR-007, API-001, API-002, TBL-001, TBL-007

## 状況
旧 ADR-003 では `search_icons` → `get_icon`（単一 ID）を必須の 2 段呼び出しにしていたため、複数アイコンを使う React 画面でツール往復が多発し、トークンと待ち時間を浪費していた。また `format: "html"` が利用側 `node_modules/iconkit` の存在を前提にしており破綻していた。

## 決定
- `search_icons` の応答に `package` とバリアント別 `reactNames`（`IconSearch` / `IconSearchFilled`）を含め、React 利用時は 1 回で完結させる（SVG は含めない）。
- `get_icon` は `ids: string[]` の一括取得に対応し、形式は `svg`（単一 `icons.json` から遅延読込）と `react` の 2 種とする（`html` は廃止）。

## 代替案
| 案 | 良い点 | 悪い点 | 不採用の理由 |
|---|---|---|---|
| 旧 ADR-003（毎回単一 `get_icon`） | `search_icons` の項目がわずかに少ない | アイコン数分のツール往復が発生し総トークンが増える | REQ-010 に逆行する |
| `search_icons` に SVG も同梱 | どの環境でも 1 回完結 | 20 件分の SVG で数千トークンを消費する | REQ-010 に反する |

## 影響
- React 主用途のツール呼び出しが 1 回に減る。
- 個別 SVG ファイル群を廃止し `dist/icons.json` 1 ファイルに集約できる（NFR-014）。
