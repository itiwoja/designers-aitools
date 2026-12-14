# 07. システムアーキテクチャ
- プロジェクト：iconkit ／ 版数：v0.3（2026-12-14） ／ インプット：[05_non_functional.md](05_non_functional.md)、[06_ux_design.md](06_ux_design.md)

> **3行で**
> 1. `ikki-server`（Node.js 22.13+ / 稼働中 v26.14.0）に常駐する 1 プロセス構成で、`Hono` 上に Streamable HTTP MCP と Web 管理 UI を統合します。
> 2. 永続ストアは Node 標準 `node:sqlite`（WAL モード、単一ファイル `data/iconkit.db`）で、外部 DB もネイティブビルドも不要です。
> 3. 非ローカル待ち受け時の `ICONKIT_TOKEN` 必須フェイルセーフ、サーバー側 SVG サニタイズ、厳格な CSP で安全性を担保します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| Q-02 | トレードオフ | 他 PC からの接続経路 | A: Tailscale 等のプライベート網＋`ICONKIT_TOKEN` ／ B: リバースプロキシ HTTPS 公開＋`ICONKIT_TOKEN` | A（自分専用のためインターネット露出面を最小化できる） | [NFR-005](05_non_functional.md) |

## 全体図
```mermaid
flowchart LR
  Agent([AI エージェント]) -->|POST /mcp<br>Streamable HTTP| Hono
  Owner([オーナーブラウザ]) -->|GET /・/api/*| Hono
  subgraph Server[ikki-server: iconkit プロセス]
    Hono[Hono + AuthMiddleware] --> MCP[McpHandler<br>5 ツール]
    Hono --> REST[RestHandler + Web UI]
    MCP --> Core[Search / Sanitizer / Repo]
    REST --> Core
  end
  Core <--> DB[(data/iconkit.db<br>node:sqlite WAL)]
```
見てほしいところ：MCP と Web UI の両方が共通の `SearchEngine` / `SvgSanitizer` / `IconRepository` を通るため、検証と検索挙動が完全に一致します。

## 要点
- [レベル1〜3 C4 図](#レベル1コンテキスト図)：外部依存ゼロの 1 プロセス内コンポーネント構成
- [技術スタック](#技術スタック)：`Hono`・`@modelcontextprotocol/sdk`・`node:sqlite`・`Intl.Segmenter`・`zod`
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
  In[HTTP Request] --> Auth[AuthMiddleware<br>Bearer / Cookie / Failsafe]
  Auth -->|/mcp| McpH[McpHandler<br>zod引数検証]
  Auth -->|/api/*| RestH[RestHandler<br>zod引数検証]
  Auth -->|/| Static[Web UI 静的配信 + CSP]
  McpH --> Search[SearchEngine<br>Intl.Segmenter + スコア加算]
  RestH --> Search
  McpH --> San[SvgSanitizer<br>64KB制限・危険要素除去]
  RestH --> San
  Search --> Repo[IconRepository<br>node:sqlite]
  San --> Repo
  McpH --> Repo
  RestH --> Repo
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
| SVG サニタイズ | 自前の軽量パーサー/サニタイザー | `svgo` 等の過剰依存なしで危険要素・属性除去と正規化が可能 | `svgo`, DOMPurify |
| Web UI | バニラ HTML / CSS / TS（外部 CDN なし） | ビルド最小・厳格な CSP 適用・長寿命 | React, Vue |
| テスト | `vitest` | 検索・サニタイズ・MCP/REST 結合テストを高速実行 | `node:test` |

## コンポーネント構成と責務
| コンポーネント | 責務 | 参照 |
|---|---|---|
| `ConfigLoader` | 環境変数検証、非ループバック待ち受け時の `ICONKIT_TOKEN` 未設定チェック（起動拒否） | FR-001 |
| `AuthMiddleware` | Bearer Token / HttpOnly Cookie のタイミングセーフ検証、`/api/auth/login` レート制限 | FR-001, FR-009 |
| `McpHandler` | `StreamableHTTPServerTransport` による `search_icons` / `get_icon` / `register_icon` / `list_categories` / `delete_icon` 処理 | FR-002〜005 |
| `RestHandler` | `/health` と `/api/*`（一覧・登録・更新・削除・ログイン）の HTTP 処理 | FR-007〜009 |
| `SearchEngine` | `Intl.Segmenter` 分割、ストップワード除去、重み付きスコア計算＋複数語ボーナス | FR-002 |
| `SvgSanitizer` | 64KB 上限、`<svg>`/`viewBox` 検証、危険要素/属性除去、`aria-hidden="true"` 付与 | FR-006 |
| `IconRepository` | `node:sqlite`（WAL）への CRUD・タグ正規化・トランザクション管理 | 08_database |

## デプロイ構成・環境
- 常駐方法：`ikki-server` 上で `systemd`（ユーザーサービスまたはシステムサービス、`Restart=on-failure`）により常駐起動する。
- 環境変数：
  - `HOST`（既定 `127.0.0.1`）
  - `PORT`（既定 `3840`）
  - `ICONKIT_DB_PATH`（既定 `./data/iconkit.db`）
  - `ICONKIT_TOKEN`（任意。`HOST` がループバック以外のときは必須）
- バックアップ：`data/iconkit.db` を `sqlite3` / `VACUUM INTO` で定期バックアップするだけで全アセットを保全可能。

## 認証・認可方式
- 単一オーナーモデルのため認可ロールは「未認証」と「オーナー/許可済みエージェント」の 2 状態のみ。
- `ICONKIT_TOKEN` 設定時：MCP は `Authorization: Bearer <TOKEN>`、Web UI は `POST /api/auth/login` 経由の `HttpOnly; SameSite=Strict` Cookie（内部で署名/HMAC トークンまたはハッシュ一致を検証）を使用。
- 失敗レート制限：`POST /api/auth/login` は同一送信元 IP あたり 1 分間 10 回超の失敗で `429 Too Many Requests` を返す。

## 外部連携・ログ・監視
- 外部連携なし（NFR-008）。
- ログは標準出力／標準エラー出力へ構造化ログ（起動・エラー・認証失敗のみ、トークン値はマスク）を出し、`journald` 等で参照する。

## 主要な設計判断（ADR）
| ADR | 決定 | 状態 |
|---|---|---|
| [ADR-002](adr/ADR-002-typescript.md) | 言語は TypeScript（Node.js 22.13+、稼働環境 v26.14.0） | 承認（改訂） |
| [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md) | `ikki-server` 常駐の Streamable HTTP MCP＋Web UI 1 プロセス構成 | 承認（ADR-001, 008 を置換） |
| [ADR-010](adr/ADR-010-start-empty-grow-asset-library.md) | 空の状態から登録して育てるアセット集にする | 承認（ADR-004, 007 を置換） |
| [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md) | 検索は SVG なし、取得は一括、登録・更新・削除も MCP 提供 | 承認（ADR-006 を置換） |
| [ADR-012](adr/ADR-012-sqlite-single-file-storage.md) | 永続ストアに `node:sqlite` 単一ファイルを採用 | 承認 |
