# 04. 機能仕様
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：[03_use_cases.md](03_use_cases.md)

> **3行で**
> 1. サーバー起動・保護・認証（FR-001）、MCP 読み書き 5 ツール（FR-002〜005）、SVG サニタイズ（FR-006）、Web 管理 UI（FR-007〜009）、自動バックアップ（FR-010）の 10 機能で構成します。
> 2. 検索はメモリ上の索引に対し `Intl.Segmenter`（`ja`）分割＋重み付きスコア加算、SVG は構文木＋許可リストで安全化してから保存します。
> 3. AI が作成・上書きしたものは「要確認」に入り、オーナーが Web UI で確認・修正するまで区別されます。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-01 | リスク | AI がアセット集を使わず絵文字・自作 SVG を使う、または無確認で低品質な SVG を登録する | — | ツール説明に検索優先・確認後登録を明記し、AI 登録分は `needs_review = 1` で Web UI の「要確認」に溜める | [FR-002](#fr-002search_icons日本語複合語タグ検索), [FR-004](#fr-004register_icon登録上書き) |
| R-02 | リスク | 不正な SVG による Web UI 上の XSS、スタイル・ID 衝突、DB 肥大化 | — | 許可リスト方式サニタイズ、64KB 上限、厳格な CSP | [FR-006](#fr-006svg-サニタイズ正規化) |

## 全体図
```mermaid
flowchart TB
  Req[HTTP リクエスト] --> G[FR-001 RequestGuard<br>Host・Origin・Content-Type]
  G --> FR1[FR-001 認証]
  FR1 -->|/mcp| MCP[FR-002 search / FR-003 get / FR-004 register / FR-005 categories・delete]
  FR1 -->|/api/*・/| Web[FR-007 閲覧・コピー / FR-008 登録・編集・確認・削除 / FR-009 ログイン]
  MCP --> San[FR-006 SVG サニタイズ]
  Web --> San
  San --> DB[(SQLite TBL-001・TBL-002)]
  DB -.->|書き込み後に反映| Idx[検索索引<br>メモリ]
  DB -.-> Bk[FR-010 自動バックアップ]
```
見てほしいところ：MCP と Web UI のどちらの書き込みも `FR-006` を通ってから SQLite に入り、コミット後にメモリの検索索引へ反映されます。

## 要点
- [機能一覧](#機能一覧)：`FR-001`〜`FR-010`（Must 8 件、Should 2 件）
- [FR-002](#fr-002search_icons日本語複合語タグ検索)：分割・照合・スコア・同点時の順位まで確定
- [FR-004](#fr-004register_icon登録上書き) / [FR-006](#fr-006svg-サニタイズ正規化)：上書き保護と許可リスト
- [FR-008](#fr-008web-ui-登録編集確認削除)：D&D の ID 自動提案規則・楽観ロック・要確認
- [権限マトリクス](#権限マトリクス)と [状態の定義](#スタイル作成経路要確認の定義)

---

## 詳細

## 機能一覧
| ID | 機能名 | 概要 | 関連UC | 優先度 |
|---|---|---|---|---|
| FR-001 | 起動・リクエスト保護・認証 | 設定検証、Host/Origin/Content-Type 検証、Bearer/Cookie 認証、非ローカル無認証起動拒否 | UC-005 | Must |
| FR-002 | `search_icons`（日本語複合語・タグ検索） | メモリ索引への分割＋スコア加算検索。SVG 本体を除きメタデータ返却 | UC-001 | Must |
| FR-003 | `get_icon`（複数一括 SVG 取得） | 1〜20 件の ID から SVG 本体と詳細を一括返却（合計 256KB 上限） | UC-001 | Must |
| FR-004 | `register_icon`（登録・上書き） | 検証・サニタイズ・保存。既定上書き禁止、確認済みは上書き不可（D-50） | UC-002 | Must |
| FR-005 | `list_categories` / `delete_icon` | カテゴリ・タグ集計、および指定 ID の削除 | UC-001, UC-002 | Should |
| FR-006 | SVG サニタイズ・正規化 | 構文木＋許可リスト、内部 ID 付け替え、`<style>` 拒否、警告生成 | UC-002, UC-004 | Must |
| FR-007 | Web UI 一覧・検索・プレビュー・コピー | 条件絞込、要確認フィルタ、サイズ・明暗切替、SVG コピー | UC-003 | Must |
| FR-008 | Web UI 登録・編集・確認・削除 | D&D 一括投入、編集（ID 変更含む・楽観ロック）、確認済みにする、削除 | UC-003, UC-004 | Must |
| FR-009 | Web UI ログイン認証 | `ICONKIT_TOKEN` 有効時のログイン画面と署名 Cookie | UC-005 | Must |
| FR-010 | 自動バックアップ | 起動時と 24 時間ごとの `VACUUM INTO`、世代管理 | UC-005 | Should |

## 機能詳細

### FR-001：起動・リクエスト保護・認証 〔UC-005〕
- 概要：`Hono` + `@hono/node-server` で HTTP サーバーを起動し、`POST /mcp`（MCP）、`/api/*`（REST）、`/`・`/login`・`/assets/*`（Web UI）、`/health` を提供する。
- 入力（環境変数、`zod` で検証）：`HOST`（既定 `127.0.0.1`）、`PORT`（既定 `3840`）、`ICONKIT_DB_PATH`（既定 `./data/iconkit.db`）、`ICONKIT_TOKEN`（任意・設定時は 32 文字以上）、`ICONKIT_BACKUP_DIR`（既定 `<DB と同じ場所>/backups`）、`ICONKIT_BACKUP_KEEP`（既定 14）。
- 起動時処理：
  1. `HOST` がループバック（`127.0.0.1` / `::1` / `localhost`）以外かつ `ICONKIT_TOKEN` 未設定（空文字含む）なら、理由を標準エラーに出して `exit 1`。`ICONKIT_TOKEN` が 32 文字未満でも `exit 1`。
  2. DB を開き、接続 PRAGMA 設定・マイグレーション適用（[08](08_database.md#方針)）後、メタデータを検索索引に読み込む。
  3. 起動バックアップ（FR-010）を非同期で開始し、待ち受けを開始する。`SIGTERM` で新規受付停止→DB クローズ→終了。
- リクエスト時処理（`RequestGuard` → `AuthMiddleware`、[ADR-014](adr/ADR-014-request-origin-protection.md)）：
  1. `/health` 以外の全ルートで Host / Forwarded 系ヘッダー（トークン未設定時）、Origin、Content-Type を検証する（違反は `403` / `415`）。
  2. `ICONKIT_TOKEN` 設定時、`/mcp` は `Authorization: Bearer` を、`/api/*`（`/api/auth/*` 除く）は Bearer または `iconkit_session` Cookie を検証する。比較は両辺を SHA-256 してから `crypto.timingSafeEqual`（長さ差による漏えい防止）。
- 全レスポンスに `X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`、HTML には CSP（NFR-006）と `X-Frame-Options: DENY` を付与する。
- エラー：認証失敗は `401 UNAUTHORIZED`（HTML 要求の `/` は `/login` へ 302）。

### FR-002：`search_icons`（日本語複合語・タグ検索） 〔UC-001〕
- 概要：日本語複合語・自然文・英語キーワードでアイコンを検索し、SVG 本体を除いて上位件数を返す（[API-001](09_api.md#api-001search_icons)）。
- 入力：`query`（必須 1〜200 文字）、`category`（任意）、`style`（任意：`outline` | `filled` | `custom`）、`limit`（任意、既定 20、1〜50）。
- 索引：起動時に全アイコンのメタデータ（SVG 除く）を読み込み、各フィールドを NFKC＋小文字化した文字列で保持する。書き込みはコミット成功後に該当 1 件だけ差し替える（1 プロセスなので DB と常に一致）。
- 処理：
  1. `query` を NFKC 正規化・小文字化し、空白・記号で区切ったあと `Intl.Segmenter('ja', { granularity: 'word' })` で `isWordLike` の語だけを取り出す。
  2. ストップワード（`アイコン`, `icon`, `icons`, `svg`, `画像`, `ボタン`, `マーク`, `用`, `の`, `な`, `する`, `ため`）と、**非 ASCII の 1 文字語**（`を`・`に` 等）を除去する。結果が空なら除去前の語を使う。分割前の空白区切り語も 1 トークンとして加える（`虫眼鏡` が `虫`+`眼鏡` に割れても元語で一致させるため）。重複は除く。
  3. `category`（大文字小文字無視）/ `style` 指定があれば事前に絞り込む。
  4. 各トークンについて、下表のうち**一致した最も重いもの 1 つ**の点を加算する（同じトークンで複数フィールドを二重加算しない）。一致したトークン数が 2 以上なら合計に `1 + 0.5 × (一致トークン数 − 1)` を掛ける。

  | 一致箇所 | 判定 | 重み |
  |---|---|---|
  | `id` 完全一致 | トークン = id | 100 |
  | `aliases` 完全一致 | トークン = 別名のどれか | 60 |
  | `id` の語に一致 | `-` 区切りの語のどれかがトークンで始まる | 45 |
  | `tags` 完全一致 | トークン = タグのどれか | 40 |
  | `aliases` / `tags` 部分一致 | 部分文字列として含む（トークン 2 文字以上） | 25 |
  | `description` 部分一致 | 部分文字列 | 15 |
  | `useWhen` 部分一致 | 部分文字列 | 12 |
  | `category` 一致 | 完全一致 | 10 |

  5. スコア 0 は除外。並び順は スコア降順 → `updatedAt` 降順 → `id` 昇順。
- 出力：上位 `limit` 件（API-001 の出力項目）と `total`（スコア > 0 の件数）、`hint`。
- ビジネスルール：BR-01 検索レスポンスに `svg` 文字列を含めない。

### FR-003：`get_icon`（複数一括 SVG 取得） 〔UC-001〕
- 概要：1〜20 件のアイコン ID からサニタイズ済み SVG 本体と詳細を一括返却する（[API-002](09_api.md#api-002get_icon)）。
- 処理：重複排除しつつ入力順を保って取得する。SVG 合計が 256KB を超える要素以降は `PAYLOAD_TOO_LARGE` を要素単位で返す（1 件目は必ず返す）。未発見 ID には、索引上の全 ID とのレーベンシュタイン距離 ≤ 2 または部分一致の候補を距離昇順で最大 5 件添える。
- エラー：`ids` が空または 20 件超は `INVALID_ARGUMENT`、全件未発見は `isError: true`。

### FR-004：`register_icon`（登録・上書き） 〔UC-002〕
- 概要：SVG アイコンを検証・サニタイズして新規登録または上書きする（[API-003](09_api.md#api-003register_icon)）。
- 入力：API-003 のとおり。
- 処理：
  1. `zod` で全項目を検証する（違反は `INVALID_ARGUMENT`）。
  2. FR-006 で SVG をサニタイズ・正規化し、警告を集める。
  3. `BEGIN IMMEDIATE` で既存 `id` を確認：
     - 既存なし → 作成（`source_type = 'mcp'`、`needs_review = 1`）。
     - 既存あり・`overwrite !== true` → `CONFLICT`。
     - 既存あり・`overwrite === true`・既存が `needs_review = 0` → `FORBIDDEN`（D-50）。
     - 既存あり・`overwrite === true`・`needs_review = 1` → 全項目置換（`source_type`・`created_at` は維持、`needs_review = 1`）。
  4. タグを全削除→再挿入し、コミット後に検索索引を更新する。

### FR-005：`list_categories` / `delete_icon` 〔UC-001, UC-002〕
- `list_categories`（[API-004](09_api.md#api-004list_categories)）：総件数、カテゴリ別件数と代表 ID（更新日時の新しい順に最大 5 件）、上位タグ（件数降順・同数はタグ昇順で最大 30 件）を返す。
- `delete_icon`（[API-005](09_api.md#api-005delete_icon)）：指定 `id` を物理削除する。不在時は `NOT_FOUND`、`needs_review = 0` なら `FORBIDDEN`（D-50）。

### FR-006：SVG サニタイズ・正規化 〔UC-002, UC-004〕
- 概要：登録・更新されるすべての SVG を、構文木＋許可リスト方式で安全化・正規化する（[ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)）。
- 処理・許可リスト・書き換え規則・警告：[08_database.md の SVG サニタイズ・正規化規則](08_database.md#svg-サニタイズ正規化規則) を正とする（サイズ検査 → 構文検査 → `<style>` 拒否 → 要素・属性の許可リスト → 内部 ID 付け替え → ルート正規化 → 空チェック → 再シリアライズ）。
- 冪等性：サニタイズ済み SVG を再度通しても同じ結果になること（内部 ID は `<アイコンID>__` 接頭辞が既にあれば元 ID 部分だけを取り出して付け直す）。テストで保証する。
- エラー：`PAYLOAD_TOO_LARGE`、`UNSAFE_SVG`（`reason`: `not_svg` / `style_element` / `no_viewbox` / `empty` / `parse_error`）。

### FR-007：Web UI 一覧・検索・プレビュー・コピー 〔UC-003〕
- 概要：ブラウザからアセット集を閲覧・検索し、SVG をコピーする（`SCR-001`、[API-007](09_api.md#api-007get-apiicons)）。
- 機能：キーワード検索（150ms デバウンス、`search_icons` と同じ順位）、カテゴリ・スタイル・作成経路（`all` / `mcp` / `web`）フィルタ、**「要確認」トグル（件数バッジ付き）**、並び順（更新日時降順が既定 / ID 昇順 / 関連度）、サイズ（20 / 24 / 32 / 48px）・背景（明 / 暗）切替、SVG コピー。
- コピー：`window.isSecureContext` なら `navigator.clipboard.writeText`、そうでなければ（Tailscale の `http://` 経由など）非表示 `<textarea>` + `document.execCommand('copy')` にフォールバックする。
- 表示：サニタイズ済み SVG をインライン描画する（`<style>` 拒否と内部 ID 付け替えにより、カード間でスタイル・ID が干渉しない）。

### FR-008：Web UI 登録・編集・確認・削除 〔UC-003, UC-004〕
- 概要：Web UI から SVG を追加・修正・確認・削除する（`SCR-001`、[API-008〜010, 012](09_api.md#api-008post-apiicons)）。
- 機能：
  1. `.svg` ファイルの D&D / ファイル選択による複数一括プレビューと一括登録（最大 50 件／回）。ID の自動提案規則：
     - 拡張子を除いたファイル名を NFKC → camelCase・PascalCase の境界と空白・`_`・`.` を `-` に → 小文字化 → `[a-z0-9-]` 以外を除去 → 連続 `-` を 1 つに・先頭末尾の `-` を除去 → 80 文字で切る。
     - 結果が空（例：`矢印.svg`）なら `untitled-1`, `untitled-2`… とし、行を「要入力」表示にする。
     - 既存 ID・同一バッチ内重複は行に警告を出し、「上書き」チェックか ID 修正を求める。
     - 説明は空なら ID から仮入力（`arrow-right` → `arrow right`）。カテゴリ・タグは全行一括指定欄を設ける。
  2. SVG 文字列貼付による単体登録。
  3. 詳細ペインでのメタデータ・`svg`・`id` 編集。保存時は一覧取得時の `updatedAt` を `expectedUpdatedAt` として送り、`STALE_WRITE` なら「他で更新されています。最新を読み込みますか？（入力内容は保持）」を表示する。
  4. 「確認済みにする」ボタン（`needs_review = 1` のときのみ表示）で `POST /api/icons/:id/review`。編集保存でも確認済みになる。
  5. 削除確認ダイアログ後の削除（`DELETE`）。
  6. Web からの登録・保存は常に `needs_review = 0`。

### FR-009：Web UI ログイン認証 〔UC-005〕
- 概要：`ICONKIT_TOKEN` 設定時にブラウザセッションを保護する（`SCR-002`、[API-011](09_api.md#api-011post-apiauthlogin--post-apiauthlogout)）。
- 処理：トークン入力後、`POST /api/auth/login` で検証して HMAC 署名付き `iconkit_session` Cookie（30 日）を発行する。トークン未設定時は `/login` を `/` へリダイレクトし、ログアウトボタンも表示しない。

### FR-010：自動バックアップ 〔UC-005〕
- 概要：起動時と以後 24 時間ごとに `VACUUM INTO` で DB のスナップショットを作成し、`ICONKIT_BACKUP_KEEP` 世代を保持する（[08](08_database.md#データ保持バックアップ)）。
- 前回以降に書き込みが無ければスキップする。失敗時はエラーログを出し、サービスは継続する。

## 権限マトリクス
| 機能 | 未認証 | 認証済み（またはローカル無認証）MCP | 認証済み（またはローカル無認証）Web |
|---|---|---|---|
| `GET /health` | ○ | ○ | ○ |
| `/login`・`POST /api/auth/login` | ○ | — | ○ |
| 検索・取得・カテゴリ（FR-002, 003, 005） | ×（`401`） | ○ | ○ |
| 新規登録（FR-004, FR-008） | ×（`401`） | ○ | ○ |
| 上書き・削除：要確認（`needs_review = 1`） | ×（`401`） | ○ | ○ |
| 上書き・削除：確認済み（`needs_review = 0`） | ×（`401`） | ×（`403`、D-50） | ○ |
| 確認済みにする・ID 変更（FR-008） | ×（`401`） | — | ○ |
| `SCR-001` `/` | `/login` へ 302（トークン有効時） | — | ○ |

※ すべて RequestGuard（Host / Origin / Content-Type）通過が前提。

## スタイル・作成経路・要確認の定義
| 項目 | 値 | 意味 |
|---|---|---|
| `style` | `outline` | 線画ベース。色は `stroke="currentColor"`、`fill="none"` を推奨（違反は `hardcoded_color` 警告） |
| `style` | `filled` | 塗りベース。色は `fill="currentColor"` を推奨 |
| `style` | `custom` | 多色・イラスト調・複合スタイル |
| `sourceType` | `mcp` / `web` | 作成した経路。作成後は変わらない |
| `needsReview` | `true` | AI が作成・上書きし、オーナー未確認 |
| `needsReview` | `false` | Web UI で作成・編集・確認済みにした |

## このドキュメントで決まったこと
- [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md)：読み書き 5 ツール（FR-002〜005）
- [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)：許可リスト方式サニタイズ（FR-006）
- [ADR-014](adr/ADR-014-request-origin-protection.md)：RequestGuard（FR-001）
- D-18, D-26：検索方式、フェイルセーフ認証
- D-35〜D-42, D-47, D-48：要確認フラグ、楽観ロック、ID 変更、自動バックアップ、メモリ索引と照合規則、`get_icon` 上限、警告、クリップボードのフォールバック、ループバック定義、ID 自動提案規則
