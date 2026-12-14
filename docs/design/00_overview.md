# 00. プロジェクト概要
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：v0.3 方針変更（`ikki-server` 常駐・空から開始する自分専用 SVG アセット集）

> **3行で**
> 1. `ikki-server` に常駐する自分専用の SVG アセット集サーバーで、MCP（Streamable HTTP）と同居 Web UI の両方から SVG アイコンを検索・取得・登録できます。
> 2. 初期データ 0 件の空データベース（SQLite）から始め、フロントエンド開発の中で必要な SVG を貯めて使い回します。
> 3. v0.3 はアイコン SVG のみに絞り、npm 配布・外部セット自動取込・マルチユーザー・本番 CDN ホスティングはやりません。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-01 | リスク | AI がアセット集を無視して絵文字・自作 SVG を使う、または無確認で低品質な SVG を登録する | — | ツール説明に「先に `search_icons` を呼び、該当がなければユーザー確認のうえ `register_icon` で登録する」旨を明記し、AI 作成・上書き分は `needsReview` で Web UI の「要確認」に溜める | [FR-002](04_functional_spec.md#fr-002search_icons日本語複合語タグ検索), [FR-004](04_functional_spec.md#fr-004register_icon登録上書き), [API-001](09_api.md#api-001search_icons), [API-003](09_api.md#api-003register_icon) |
| R-02 | リスク | 不正な SVG による Web UI 上の XSS、スタイル・ID 衝突、DB 肥大化 | — | 構文木＋許可リスト方式のサニタイズ（[ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)）、64KB 上限、厳格な CSP を適用する | [FR-006](04_functional_spec.md#fr-006svg-サニタイズ正規化), [NFR-006](05_non_functional.md) |

## 全体図
```mermaid
flowchart LR
  Agent([AI エージェント]) -->|POST /mcp<br>検索・取得・登録・削除| Server[iconkit サーバー<br>ikki-server 常駐]
  Owner([オーナー]) -->|Web UI<br>閲覧・D&D登録・編集・コピー| Server
  Server <--> DB[(data/iconkit.db<br>SQLite 単一ファイル)]
```
見てほしいところ：AI エージェントの MCP（読み書き）とオーナーの Web 管理 UI が同じ `ikki-server` 上の 1 プロセス・1 つの SQLite DB を共有します。

## 要点
- [エレベーターピッチ](#エレベーターピッチ)：何を・誰のために・どう解決するか
- [スコープ](#スコープin--out)：v0.3 の境界（In / Out）
- [用語集](#用語集)：アセット・ID・スタイル・タグ・登録経路・サニタイズ
- [決定事項ログ](#決定事項ログ)：v0.1〜v0.4 の全決定（D-01〜D-50）
- [トレーサビリティ表](#トレーサビリティ表)：REQ から API・TBL・SCR まで

---

## 詳細

## エレベーターピッチ
複数の案件でフロントエンドを開発する**オーナー（自分）と AI エージェント**のための **iconkit** は、毎回ゼロから SVG を作り直したり絵文字で代用したりして起こる**デザインの劣化とトークン・手間の無駄**を、**`ikki-server` 常駐の検索・登録両対応 SVG アセット集（Streamable HTTP MCP＋Web UI）** で解決する、個人専用アセット管理サーバーである。

## 背景と目的
- フロントエンド開発のたびに AI エージェントに SVG を作らせると、案件ごとに絵柄や品質がばらつき、生成トークンも毎回消費される。
- 逆に、既製アイコンセットを数千点まとめて突っ込むと不要な絵柄が増え、結局「本当に使いたい自前・厳選 SVG」が埋もれる。
- そこで **空の状態から始め**、フロント開発中に「検索して使い回す」「無ければ作って登録し資産にする」サイクルを `ikki-server` 1 箇所で回す。

## 対象ユーザー（ペルソナ概要）
- **オーナー（あなた）**：`ikki-server` を運用し、Web UI でアセット集を閲覧・コピー・D&D 登録・整理する管理者兼利用者。
- **AI エージェント**：Claude Code / Codex / pi / OpenCode 等の MCP クライアント。フロントエンド実装時に SVG を検索・一括取得し、新規作成・採用した SVG を登録する。

## スコープ（In / Out）
**In（v0.3）**
- `ikki-server` に 1 プロセスで常駐する Node.js HTTP サーバー（空の SQLite から開始）
- Streamable HTTP MCP エンドポイント（`POST /mcp`）：`search_icons`・`get_icon`・`register_icon`・`list_categories`・`delete_icon`
- 同居の Web 管理 UI（`SCR-001` 一覧・検索・明暗/サイズプレビュー・SVG コピー・単体/複数 D&D 登録・編集・削除、`SCR-002` ログイン）
- サーバー側の SVG サニタイズ・正規化（構文木＋許可リスト・内部 ID 付け替え・64KB 上限・`aria-hidden="true"` 付与）
- `ICONKIT_TOKEN` による Bearer Token / Cookie 認証、非ローカル待ち受け時のフェイルセーフ起動制御、Host / Origin 検証
- AI 作成・上書き分の「要確認」管理、楽観ロック、自動バックアップ

**Out（v0.3 ではやらない）**
- アイコン以外のデザイン素材（配色・タイポグラフィ・UI コンポーネント：`REQ-012`）
- npm パッケージ公開・`npx` 配布・CLI 予備・`SKILL.md` 生成（`REQ-013`）
- 外部アイコンセット（Tabler / Lucide 等）の専用自動取り込み・ビルドパイプライン（`REQ-014`）
- マルチユーザー・権限分離・OAuth・テレメトリ（`REQ-015`）
- 本番アプリ向けの公開 CDN ホスティング（`REQ-016`）

## 用語集
| 用語 | 英語名（コード上の名前） | 定義 |
|---|---|---|
| アセット / アイコン | icon | サーバーに保存される 1 点の SVG データと説明メタデータの組 |
| アイコン ID | id | ケバブケースの一意識別子。例：`search`、`brand-acme`（`^[a-z0-9]+(-[a-z0-9]+)*$`） |
| スタイル | style | アセットの描画種別。`outline`（線画）・`filled`（塗り）・`custom`（その他・複数色等）の 3 値 |
| タグ | tags | 検索補助用の自由語リスト。英語・日本語のどちらでも登録可 |
| 作成経路 | sourceType | 作成元を示す区分。`mcp`（AI 作成）または `web`（Web UI 作成）。作成後は変わらない |
| 要確認 | needsReview | AI が作成・上書きし、オーナーがまだ Web UI で確認していない状態 |
| 出典メモ | source | アイコンの由来（自作・参考サイト・外部素材のライセンス表記等）を残す任意文字列 |
| サニタイズ | sanitize | SVG を構文木にし、許可リストにある要素・属性だけを残して安全な `<svg>` に整える処理 |
| 楽観ロック | expectedUpdatedAt | 更新時に「読み込んだ時点の `updatedAt`」を送り、他で更新されていたら `STALE_WRITE` で拒否する仕組み |

## 決定事項ログ

<details>
<summary>決定事項一覧（D-01〜D-50）</summary>

| ID | 決定内容 | 決定者 | 理由 | 影響範囲 | ADR |
|---|---|---|---|---|---|
| D-01 | ツール本体のライセンスは MIT | ユーザー | 指示による | 01, 05 | — |
| D-02〜D-04 | （v0.1〜0.2 の Tabler 収録・stdio 主軸・目視選定方針） | ユーザー | v0.3 で D-20〜D-22 により置き換え | 履歴 | [ADR-001](adr/ADR-001-distribute-as-mcp.md), [ADR-004](adr/ADR-004-curated-by-eye.md), [ADR-007](adr/ADR-007-permissive-sets-start-with-tabler.md) |
| D-05 | 言語は TypeScript、実行環境は Node.js 22.13 以上（`ikki-server` 稼働中 v26.14.0） | ユーザー | 標準の `node:sqlite`・`Intl.Segmenter`・TS 開発を活用するため | 07 全体, NFR-009 | [ADR-002](adr/ADR-002-typescript.md) |
| D-06〜D-08 | （v0.2 の `reactNames`・`セット.名前` ID・パッケージ名方針） | ユーザー/Claude判断 | v0.3 で SVG ファースト＋読み書き API（D-23）へ置き換え | 履歴 | [ADR-006](adr/ADR-006-react-in-search-svg-on-demand.md) |
| D-09 | 細かい数値（検索上限、説明文字数、SVG 上限、応答時間など）は定石で決める | ユーザー | 往復を減らし、後から NFR で調整できるようにするため | 05 全体 | — |
| D-10 | 説明文は日本語中心（英語検索用タグ・別名も同居可） | Claude判断（おすすめ） | 利用者と AI 指示が日本語主体のため | TBL-001 | — |
| D-11〜D-17 | （v0.2 の開発スクリプト分離・`catalog.jsonl`/`icons.json` ビルド方針） | ユーザー | v0.3 で SQLite 単一ファイル＋常駐サーバー（D-20〜D-24）へ置き換え | 履歴 | [ADR-008](adr/ADR-008-separate-admin-scripts-from-package.md) |
| D-18 | 検索は `Intl.Segmenter` で日本語単語分割し、ストップワード除去のうえ重み付きスコア加算（複数語一致ボーナス）で順位付けする | ユーザー | `"検索虫眼鏡"` や `"検索 アイコン"` での 0 件を防ぐため | FR-002, API-001 | — |
| D-19 | （v0.2 の `@tabler/icons-react` バリアント名区別） | ユーザー | v0.3 で汎用 SVG アセット（`style`: `outline` / `filled` / `custom`）へ置き換え | 履歴 | — |
| D-20 | `ikki-server` に常駐する Streamable HTTP MCP サーバー＋同居 Web UI の 1 プロセス構成にする | ユーザー | 自分専用サーバーにアセットを集約し、参照と登録を一元化するため | REQ-001, 07 全体 | [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md) |
| D-21 | 外部セットの自動取り込みをやめ、空の状態から始めて AI・Web UI で育てられるアセット集にする | ユーザー | 自前・厳選 SVG だけを貯めて使い回す用途に合わせるため | REQ-011, REQ-014 | [ADR-010](adr/ADR-010-start-empty-grow-asset-library.md) |
| D-22 | npm 公開・`npx` 配布・CLI 予備・`SKILL.md` 配布は廃止する | ユーザー | 自分専用サーバーから HTTP MCP で使う前提のため | REQ-013 | [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md) |
| D-23 | MCP は `search_icons`（SVG 除外）＋ `get_icon`（一括取得）に加え、`register_icon`・`delete_icon`・`list_categories` の読み書き 5 ツール構成とする | ユーザー方針の具体化 | トークン節約と、開発中の登録・更新サイクルを両立するため | FR-002〜005, 09 | [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md) |
| D-24 | 永続ストアに Node 標準 `node:sqlite`（WAL モード、単一ファイル `data/iconkit.db`）を採用する | Claude判断（定石） | 読み書き同時発生の安全性と単一ファイル運用の手軽さを両立するため | 08 全体, NFR-007 | [ADR-012](adr/ADR-012-sqlite-single-file-storage.md) |
| D-25 | HTTP フレームワークに `Hono` + `@hono/node-server` を採用し、`@modelcontextprotocol/sdk` の `StreamableHTTPServerTransport`（ステートレス）を統合する | Claude判断（おすすめ） | ルーティング・認証ミドルウェア・静的配信・MCP を簡潔に 1 プロセスへ収めるため | 07 全体, NFR-010 | [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md) |
| D-26 | `ICONKIT_TOKEN` 未設定時は `127.0.0.1` バインドのみ許可し、非ループバックバインド時は起動拒否するフェイルセーフを設ける | Claude判断（定石） | ローカル開発の手軽さと外部公開時の安全性を両立するため | REQ-010, FR-001, NFR-005 | — |
| D-27 | SVG 登録時は 64KB 上限・`viewBox` 必須・`aria-hidden="true"` 既定付与を行う（危険要素の除去方式は D-30 で拒否リストから許可リストへ置き換え） | Claude判断（定石） | Web UI の XSS と肥大化を防ぐため | FR-006, NFR-006 | [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md), [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md) |
| D-28 | Web UI はビルド不要または最小静的配信のバニラ HTML/CSS/TS とし、厳格な CSP を付与する | Claude判断（定石） | 個人管理画面として軽量・長寿命・安全に保つため | 06 全体, NFR-006 | — |
| D-29 | Web UI の既定並び順は更新日時が新しい順（`q` 入力中は関連度順）とする（Q-01 を解決） | Claude判断（おすすめ採用） | AI が登録した直後の SVG をすぐ確認でき、並び替えはいつでも切り替えられるため | SCR-001, API-007 | — |
| D-30 | SVG サニタイズは `htmlparser2` で構文木にして許可リストの要素・属性だけを残す方式にする | Claude判断（定石） | 拒否リストは列挙漏れがそのまま XSS になるため | FR-006, NFR-006 | [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md) |
| D-31 | `<style>` 要素を含む SVG は拒否し（`UNSAFE_SVG` / `style_element`）、`style` 属性は許可プロパティのみ残す | Claude判断（定石） | インライン表示時にページ全体・他アイコンへスタイルが漏れるため | FR-006 | [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md) |
| D-32 | 内部 ID を `<アイコンID>__<元ID>` に付け替えて参照も書き換え、ルートの `width`/`height` は除去して `focusable="false"` を付ける | Claude判断（定石） | 同一ページに複数 SVG を置いたときのグラデーション等の衝突を防ぎ、サイズを利用側に委ねるため | FR-006 | [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md) |
| D-33 | 全 `/mcp`・`/api/*` に Host（無認証時）・Origin・Content-Type 検証をかけ、CORS ヘッダーは返さない | Claude判断（定石） | 無認証ローカルモードでも CSRF・DNS リバインディング・ローカルプロキシ経由の誤公開を防ぐため | FR-001, NFR-013 | [ADR-014](adr/ADR-014-request-origin-protection.md) |
| D-34 | Web セッションは `ICONKIT_TOKEN` を鍵とする HMAC 署名 Cookie（30 日、サーバー側状態なし）とし、トークンは 32 文字以上を必須にする | Claude判断（定石） | 再起動でログインが切れず、トークン変更で全端末を失効できるため | FR-009, API-011 | — |
| D-35 | `source_type` は作成経路として不変にし、別に `needs_review`（MCP 作成・上書きで 1、Web 操作で 0）を持つ | Claude判断（おすすめ） | v0.3 では Web 編集で `mcp` が `web` に変わり「AI が作った」情報と「未確認」の区別が失われたため | TBL-001, FR-007, FR-008, API-012 | — |
| D-36 | Web からの更新は `expectedUpdatedAt` による楽観ロックとし、不一致は `409 STALE_WRITE` | Claude判断（定石） | AI の上書きとオーナーの編集が重なったときの更新消失を防ぐため | FR-008, API-009, API-012 | — |
| D-37 | Web UI の PATCH で ID 変更を許可する（タグは `ON UPDATE CASCADE`） | Claude判断（おすすめ） | D&D の自動提案 ID や AI の命名を後から直せるようにするため。利用先は SVG をコピーして使うので ID 変更の影響を受けない | FR-008, API-009, TBL-002 | — |
| D-38 | 起動時と 24 時間ごとに `VACUUM INTO` で自動バックアップし、14 世代保持する | Claude判断（定石） | 物理削除と AI の書き込み権限があるため、外部ツールに頼らない復旧手段が要るため | FR-010, NFR-007 | — |
| D-39 | 検索はメモリ上の索引（SVG を除くメタデータ）に対して行い、書き込みのコミット後に該当 1 件を差し替える。1 トークンは最も重い一致 1 つだけを加点する | Claude判断（定石） | 5,000 件でも p95 50ms を守り、同じ語の二重加算による順位の歪みを防ぐため | FR-002, NFR-002 | — |
| D-40 | `search_icons` に `svgBytes` を載せ、`get_icon` は 1 応答の SVG 合計を 256KB までにする | Claude判断（定石） | 大きなイラスト SVG を 20 件取得してコンテキストを溢れさせないため | FR-003, API-001, API-002 | — |
| D-41 | 登録・更新は成功時も `warnings[]`（`hardcoded_color`・`removed_content`・`large_svg`・`new_category`）を返し、カテゴリは大文字小文字を無視して既存表記に寄せる | Claude判断（おすすめ） | 色が固定された outline アイコンやカテゴリの表記ゆれを登録時に気付かせるため | FR-004, FR-006, API-003 | — |
| D-42 | Web UI のコピーは非 HTTPS（安全でないコンテキスト）では `execCommand('copy')` にフォールバックする | Claude判断（定石） | Tailscale の `http://` 経由では `navigator.clipboard` が使えないため | FR-007 | — |
| D-43 | MCP はステートレス Streamable HTTP（JSON 応答）とし、リクエストごとにサーバー/トランスポートを生成、`GET`/`DELETE /mcp` は 405 | Claude判断（定石） | 通知・ストリーミングが不要で、セッション管理を持たずに済むため | FR-001, API-001〜005 | [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md) |
| D-44 | スキーマ版数は `PRAGMA user_version` で管理し、起動時に番号付きマイグレーションを適用する | Claude判断（定石） | 将来の列追加を安全に行うため | 08 全体 | — |
| D-45 | Web UI は `tsc` で ES Modules に変換するだけでバンドラを使わない | Claude判断（定石） | D-28 の「最小ビルド」を具体化するため | 07, 11 | — |
| D-46 | MCP ツール呼び出しごとに `tool`・`durationMs`・`resultCount`・`ids` を JSON Lines で記録する | Claude判断（定石） | KPI（検索利用率・0 件率）を測れるようにするため | NFR-014 | — |
| D-47 | 無認証で許すループバックは `127.0.0.1` / `::1` / `localhost` の 3 つに統一する | Claude判断（定石） | v0.3 では FR-001 と NFR-005 で定義がずれていたため | FR-001, NFR-005 | — |
| D-48 | D&D の ID 自動提案はファイル名を ASCII ケバブケース化し、空になれば `untitled-N` として要入力にする | Claude判断（定石） | 日本語ファイル名などで不正 ID が生成されるのを防ぐため | FR-008 | — |
| D-49 | 他 PC からは `tailscale serve`（tailnet 内 HTTPS）経由で接続し、iconkit は `127.0.0.1` 待ち受けのまま `ICONKIT_TOKEN` を設定する（Q-02 を解決） | ユーザー（おすすめ採用） | インターネット露出ゼロのまま HTTPS になり、クリップボード API と `Secure` Cookie がそのまま使えるため | NFR-005, 11 §10 | [ADR-014](adr/ADR-014-request-origin-protection.md) |
| D-50 | MCP からはオーナー確認済み（`needs_review = 0`）のアイコンを上書き・削除できない（`FORBIDDEN`）。AI 未確認分のみ可（Q-03 を解決） | ユーザー（おすすめ採用） | AI の誤操作で確認済み資産が消える・差し替わるのを構造的に防ぐため | FR-004, FR-005, API-003, API-005 | — |

</details>

## ID体系
| 接頭辞 | 対象 | 参照元 |
|---|---|---|
| REQ-001 | 要件 | — |
| US-001 | ユーザーストーリー | REQ |
| UC-001 | ユースケース | US |
| FR-001 | 機能要件 | UC / US |
| NFR-001 | 非機能要件 | REQ |
| SCR-001 | 画面 | FR |
| TBL-001 | テーブル（SQLite） | FR |
| API-001 | MCP ツール / REST エンドポイント | FR / SCR |
| ADR-001 | 設計判断の記録 | 任意 |
| Q-01 / R-01 | 判断してほしいこと | 任意 |

## トレーサビリティ表
| REQ | US | UC | FR | SCR | API | TBL |
|---|---|---|---|---|---|---|
| REQ-001 常駐サーバー | US-001, US-006 | UC-005 | FR-001 | — | API-006 | — |
| REQ-002 用途・タグ検索 | US-002 | UC-001 | FR-002 | SCR-001 | API-001, API-007 | TBL-001, TBL-002 |
| REQ-003 SVG除外検索・一括取得 | US-001, US-003 | UC-001 | FR-002, FR-003 | — | API-001, API-002 | TBL-001, TBL-002 |
| REQ-004 MCP 登録・更新・削除 | US-004 | UC-002 | FR-004, FR-005, FR-010 | — | API-003, API-005 | TBL-001, TBL-002 |
| REQ-005 Web UI 管理・D&D登録 | US-005 | UC-003, UC-004 | FR-007, FR-008 | SCR-001 | API-007〜010, API-012 | TBL-001, TBL-002 |
| REQ-006 HTTP MCP 共通接続 | US-006 | UC-005 | FR-001 | — | API-001〜005 | — |
| REQ-007 メタデータ管理 | US-002, US-004, US-005 | UC-001〜004 | FR-002, FR-004, FR-007, FR-008 | SCR-001 | API-001, API-003, API-007〜009 | TBL-001, TBL-002 |
| REQ-008 カテゴリ・タグ把握 | US-002 | UC-001 | FR-005 | SCR-001 | API-004, API-007 | TBL-001, TBL-002 |
| REQ-009 SVG サニタイズ・正規化 | US-003, US-004, US-005 | UC-002, UC-004 | FR-006 | — | API-003, API-008, API-009 | TBL-001 |
| REQ-010 認証・フェイルセーフ | US-006 | UC-005 | FR-001, FR-009 | SCR-002 | API-001〜012 | — |
| REQ-011 空から開始 | US-004, US-005 | UC-002, UC-004 | FR-004, FR-008 | SCR-001 | API-003, API-008 | TBL-001 |
| REQ-017 誤操作からの復旧 | US-004 | UC-002, UC-005 | FR-004, FR-005, FR-010 | — | API-003, API-005 | TBL-001 |
| REQ-012〜016（Won't） | — | — | — | — | — | — |

## ドキュメント索引
| ファイル | 内容 |
|---|---|
| [01_requirements.md](01_requirements.md) | 要件定義 |
| [02_user_stories.md](02_user_stories.md) | ユーザーストーリー |
| [03_use_cases.md](03_use_cases.md) | ユースケース |
| [04_functional_spec.md](04_functional_spec.md) | 機能仕様 |
| [05_non_functional.md](05_non_functional.md) | 非機能要件 |
| [06_ux_design.md](06_ux_design.md) | Web 管理 UI の UX 設計 |
| [07_architecture.md](07_architecture.md) | アーキテクチャ・技術スタック |
| [08_database.md](08_database.md) | DB 設計（SQLite） |
| [09_api.md](09_api.md) | API 設計（MCP ツール + REST） |
| [10_diagrams.md](10_diagrams.md) | ER 図・シーケンス図・状態遷移図 |
| [11_tech_spec.md](11_tech_spec.md) | 技術仕様書 |
| [README.md](README.md) | 読む入口 |

## このドキュメントで決まったこと
- [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md)：`ikki-server` 常駐の Streamable HTTP MCP＋Web UI 1 プロセス構成（D-20、D-22）
- [ADR-010](adr/ADR-010-start-empty-grow-asset-library.md)：空から開始し開発の中で育てるアセット集（D-21）
- [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md)：SVG ファースト＋読み書き 5 ツール構成（D-23、D-27）
- [ADR-012](adr/ADR-012-sqlite-single-file-storage.md)：`node:sqlite` 単一ファイル永続化（D-24）
- [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)：構文木＋許可リスト方式の SVG サニタイズ（D-30〜D-32）
- [ADR-014](adr/ADR-014-request-origin-protection.md)：Host / Origin / Content-Type 検証（D-33）
- D-29, D-34〜D-50：v0.4 の詳細設計（並び順、Cookie、要確認、楽観ロック、ID 変更、バックアップ、検索索引、取得上限、警告、コピー、MCP ステートレス、マイグレーション、ビルド、ログ、ループバック、ID 提案）
