# 07. システムアーキテクチャ
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：[05_non_functional.md](05_non_functional.md)、[06_ux_design.md](06_ux_design.md)

> **3行で**
> 1. `ikki-server`（Node.js 22.13+ / 稼働中 v26.14.0）に常駐する 1 プロセス構成で、`Hono` 上に Streamable HTTP MCP と Web 管理 UI を統合します。
> 2. 永続ストアは Node 標準 `node:sqlite`（WAL モード、単一ファイル `data/iconkit.db`）で、外部 DB もネイティブビルドも不要です。
> 3. 非ローカル待ち受け時の `ICONKIT_TOKEN` 必須フェイルセーフ、Host / Origin 検証、許可リスト方式の SVG サニタイズ、厳格な CSP で安全性を担保します。

## 🧭 判断してほしいこと
なし（Q-01〜Q-03 は v0.4 で決定済み：D-29, D-49, D-50）

## 全体図
```mermaid
flowchart LR
  Agent([AI エージェント]) -->|POST /mcp<br>Streamable HTTP| Hono
  Owner([オーナーブラウザ]) -->|GET /・/api/*| Hono
  subgraph Server[ikki-server: iconkit プロセス]
    Hono[Hono + RequestGuard + AuthMiddleware] --> MCP[McpHandler<br>5 ツール]
    Hono --> REST[RestHandler + Web UI]
    MCP --> Core[Search / Sanitizer / Repo]
    REST --> Core
  end
  Core <--> DB[(data/iconkit.db<br>node:sqlite WAL)]
```
見てほしいところ：MCP と Web UI の両方が共通の `SearchEngine` / `SvgSanitizer` / `IconRepository` を通るため、検証と検索挙動が完全に一致します。

## 要点
- [レベル1〜3 C4 図](#レベル1コンテキスト図)：外部依存ゼロの 1 プロセス内コンポーネント構成
- [技術スタック](#技術スタック)：`Hono`・`@modelcontextprotocol/sdk`・`node:sqlite`・`Intl.Segmenter`・`zod`・`htmlparser2`
- [ディレクトリ構成](#ディレクトリ構成)：`src/` のモジュール分割と Web UI のビルド方法
- [デプロイ・常駐構成](#デプロイ構成環境)：`systemd` 常駐・環境変数・SQLite バックアップ
- [認証・セキュリティ](#認証認可方式)：`ICONKIT_TOKEN` フェイルセーフとレート制限

---

## 詳細

## レベル1：コンテキスト図
```mermaid
flowchart LR
  Owner([オーナー]) -->|Web UI 閲覧・D&D登録・整理| S[iconkit サーバー<br>ikki-server]
  Agent([AI エージェント]) -->|Streamable HTTP MCP| S
```
外部システムとの通信は行いません（完全自己完結・オフライン動作可、NFR-008）。

## レベル2：コンテナ図
```mermaid
flowchart TB
  subgraph ikki[ikki-server]
    subgraph proc[iconkit Node.js プロセス]
      HTTP[Hono HTTP Server]
      MCP[Streamable HTTP MCP]
      UI[Web 管理 UI 静的配信]
      Repo[SQLite アクセス層]
    end
    DB[(data/iconkit.db + WAL)]
  end
  Agent([AI エージェント]) -->|POST /mcp| HTTP
  Browser([オーナーブラウザ]) -->|GET /・/api/*| HTTP
  HTTP --> MCP
  HTTP --> UI
  MCP --> Repo
  HTTP --> Repo
  Repo <--> DB
```
見てほしいところ：Web UI も同じ `Hono` プロセスから配信するため、CORS 設定や別サーバー起動が不要です。

## レベル3：コンポーネント図
```mermaid
flowchart TB
  In[HTTP Request] --> Guard[RequestGuard<br>Host / Origin / Content-Type / bodyLimit] --> Auth[AuthMiddleware<br>Bearer / Cookie]
  Auth -->|/mcp| McpH[McpHandler<br>zod引数検証]
  Auth -->|/api/*| RestH[RestHandler<br>zod引数検証]
  Auth -->|/| Static[Web UI 静的配信 + CSP]
  McpH --> Search[SearchEngine<br>メモリ索引 + Intl.Segmenter + スコア加算]
  RestH --> Search
  McpH --> San[SvgSanitizer<br>htmlparser2 + 許可リスト]
  RestH --> San
  Search --> Repo[IconRepository<br>node:sqlite]
  San --> Repo
  McpH --> Repo
  RestH --> Repo
  Repo -.->|コミット後に差分反映| Search
  Backup[BackupScheduler] --> Repo
```

## 技術スタック
| レイヤー | 採用技術 | 理由 | 代替案 |
|---|---|---|---|
| 言語 | TypeScript | ADR-002（型安全と開発効率） | Python, Go |
| 実行環境 | Node.js 22.13+（`ikki-server` v26.14.0） | 標準の `node:sqlite`・`Intl.Segmenter`・`node:crypto` が使える | Bun, Deno |
| HTTP サーバー | `Hono` + `@hono/node-server` | 軽量・標準 Request/Response ベースでミドルウェアと静的配信が簡潔 | `node:http` 生実装, Express |
| MCP | `@modelcontextprotocol/sdk` | 公式 SDK の `StreamableHTTPServerTransport`（ステートレス）を使用 | 自作 JSON-RPC |
| スキーマ検証 | `zod` | MCP ツール引数・REST 入力・環境変数の統一検証 | ajv, 手書き検証 |
| 日本語検索分割 | Node 標準 `Intl.Segmenter` | 外部辞書なしで日本語複合語を単語分割できる | 空白分割のみ, kuromoji |
| 永続ストア | Node 標準 `node:sqlite`（`DatabaseSync`） | 外部 DB 不要・ネイティブビルド不要・WAL で安全（ADR-012） | JSON ファイル, `better-sqlite3` |
| SVG パース・サニタイズ | `htmlparser2`（`xmlMode`）+ `domhandler` + `dom-serializer` の上に自前の許可リスト処理 | 純 JS・軽量で構文木を扱え、許可リスト方式で列挙漏れを防げる（ADR-013） | 正規表現の自前実装（v0.3）, DOMPurify + jsdom, `svgo` |
| Web UI | バニラ HTML / CSS / TS（外部 CDN なし）。`tsc` で ES Modules に変換して `dist/web/` から配信（バンドラなし） | ビルド最小・厳格な CSP 適用・長寿命 | React, Vue, Vite |
| テスト | `vitest` | 検索・サニタイズ・MCP/REST 結合テストを高速実行 | `node:test` |

## コンポーネント構成と責務
| コンポーネント | 責務 | 参照 |
|---|---|---|
| `ConfigLoader` | 環境変数検証、非ループバック待ち受け時の `ICONKIT_TOKEN` 未設定・32 文字未満チェック（起動拒否） | FR-001 |
| `RequestGuard` | Host / Forwarded 系ヘッダー（無認証時）・Origin・Content-Type・ボディ上限の検証、セキュリティヘッダー付与 | FR-001, ADR-014 |
| `AuthMiddleware` | Bearer Token / HMAC 署名 Cookie のタイミングセーフ検証、`/api/auth/login` レート制限（メモリ上の IP 別カウンタ） | FR-001, FR-009 |
| `McpHandler` | リクエストごとに `McpServer` + `StreamableHTTPServerTransport`（ステートレス・JSON 応答）を生成し、5 ツールを処理。呼び出しログを出す | FR-002〜005 |
| `IconService` | MCP と REST 共通の業務ロジック（登録・上書き判定・D-50 の権限判定・楽観ロック・警告集約）。Handler はこれを呼ぶだけ | FR-004, FR-008 |
| `RestHandler` | `/health` と `/api/*`（一覧・登録・更新・削除・ログイン）の HTTP 処理 | FR-007〜009 |
| `SearchEngine` | メモリ索引の保持・差分更新、`Intl.Segmenter` 分割、ストップワード除去、重み付きスコア計算＋複数語ボーナス、近似 ID 候補 | FR-002, FR-003 |
| `SvgSanitizer` | 純粋関数 `sanitize(svg, iconId) → { svg, bytes, warnings } \| error`。許可リスト・内部 ID 付け替え・ルート正規化 | FR-006 |
| `IconRepository` | `node:sqlite`（WAL）への CRUD・タグ正規化・トランザクション管理・マイグレーション | 08_database |
| `BackupScheduler` | 起動時と 24 時間ごとの `VACUUM INTO`、世代削除 | FR-010 |

## ディレクトリ構成
```
src/
  main.ts              # 起動・シグナル処理
  config.ts            # ConfigLoader
  http/
    app.ts             # Hono 組み立て（ルート・ミドルウェア順序）
    guard.ts           # RequestGuard
    auth.ts            # AuthMiddleware・Cookie 署名
    rest.ts            # RestHandler（API-006〜012）
    mcp.ts             # McpHandler（API-001〜005・ツール説明文）
  core/
    icon-service.ts    # IconService
    search.ts          # SearchEngine
    sanitize/          # SvgSanitizer（allowlist.ts・rewrite-ids.ts・index.ts）
    schema.ts          # zod スキーマ（MCP / REST 共通）
    errors.ts          # エラーコードと HTTP ステータスの対応
  db/
    repository.ts      # IconRepository
    backup.ts          # BackupScheduler
    migrations/001_init.sql
web/                   # index.html・login.html・*.css・*.ts（tsc → dist/web）
test/                  # unit / integration / fixtures（危険 SVG サンプル集）
```
- 依存の向き：`http → core → db`。`core/sanitize` と `core/search` は I/O を持たない純粋モジュールにしてテストしやすくする。

## デプロイ構成・環境
- 常駐方法：`ikki-server` 上で `systemd`（ユーザーサービスまたはシステムサービス、`Restart=on-failure`）により常駐起動する。ユニット例は [11_tech_spec.md](11_tech_spec.md#10-環境設定環境変数一覧各エージェント接続例)。
- 環境変数：
  - `HOST`（既定 `127.0.0.1`）
  - `PORT`（既定 `3840`）
  - `ICONKIT_DB_PATH`（既定 `./data/iconkit.db`）
  - `ICONKIT_TOKEN`（任意。`HOST` がループバック以外のときは必須・32 文字以上。`openssl rand -base64 32` で生成）
  - `ICONKIT_BACKUP_DIR`（既定 `<DB と同じ場所>/backups`）、`ICONKIT_BACKUP_KEEP`（既定 14）
- バックアップ：サーバー自身が自動で取得する（FR-010）。外部ツール（`sqlite3` CLI）は不要。

## 認証・認可方式
- 単一オーナーモデルのため認可ロールは「未認証」と「オーナー/許可済みエージェント」の 2 状態のみ。
- 前段の `RequestGuard` が Host / Origin / Content-Type を検証する（無認証ローカルモードでも有効。[ADR-014](adr/ADR-014-request-origin-protection.md)）。
- `ICONKIT_TOKEN` 設定時：MCP は `Authorization: Bearer <TOKEN>`、Web UI は `POST /api/auth/login` 経由の `iconkit_session` Cookie（`v1.<発行秒>.<HMAC-SHA256>`、30 日、`HttpOnly; SameSite=Strict`）を使用。サーバー側にセッションは持たず、トークン変更で全 Cookie が無効になる。
- 権限：MCP からは確認済みアイコンを上書き・削除できない（D-50、`IconService` で判定）。
- 失敗レート制限：`POST /api/auth/login` は同一送信元 IP あたり 1 分間 10 回超の失敗で `429 Too Many Requests` を返す。

## 外部連携・ログ・監視
- 外部連携なし（NFR-008）。
- ログは標準出力へ JSON Lines（起動・エラー・認証失敗・403/415・MCP ツール呼び出し）を出し、`journald` で参照する（NFR-014）。トークン・Cookie・SVG 本体は出さない。

## 主要な設計判断（ADR）
| ADR | 決定 | 状態 |
|---|---|---|
| [ADR-002](adr/ADR-002-typescript.md) | 言語は TypeScript（Node.js 22.13+、稼働環境 v26.14.0） | 承認（改訂） |
| [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md) | `ikki-server` 常駐の Streamable HTTP MCP＋Web UI 1 プロセス構成 | 承認（ADR-001, 008 を置換） |
| [ADR-010](adr/ADR-010-start-empty-grow-asset-library.md) | 空の状態から登録して育てるアセット集にする | 承認（ADR-004, 007 を置換） |
| [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md) | 検索は SVG なし、取得は一括、登録・更新・削除も MCP 提供 | 承認（ADR-006 を置換） |
| [ADR-012](adr/ADR-012-sqlite-single-file-storage.md) | 永続ストアに `node:sqlite` 単一ファイルを採用 | 承認 |
| [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md) | SVG サニタイズを構文木＋許可リスト方式にする | 承認 |
| [ADR-014](adr/ADR-014-request-origin-protection.md) | Host / Origin / Content-Type 検証で外部 Web ページからの書き込みを防ぐ | 承認 |
