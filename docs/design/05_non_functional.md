# 05. 非機能要件
- プロジェクト：iconkit ／ 版数：v0.3（2026-12-14） ／ インプット：[01_requirements.md](01_requirements.md)

> **3行で**
> 1. `ikki-server` 常駐の軽量サーバーとして、起動 1 秒以内・API/MCP 応答 p95 50ms 以内・検索 1 回 1,500 トークン以内を満たします。
> 2. 書き込み API を持つため、非ローカル待ち受け時は `ICONKIT_TOKEN` 必須のフェイルセーフ、SVG サニタイズ、厳格な CSP を適用します。
> 3. データは SQLite（WAL モード）単一ファイルに保存し、テレメトリなし・外部通信なし・追加インフラ費用 0 円で運用します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| Q-02 | トレードオフ | 他 PC からの接続経路 | A: Tailscale 等のプライベート網＋`ICONKIT_TOKEN` ／ B: リバースプロキシ HTTPS 公開＋`ICONKIT_TOKEN` | A（自分専用のためインターネット露出面を最小化できる） | NFR-005 |
| R-02 | リスク | 不正な SVG による Web UI 上の XSS や DB 肥大化 | — | 登録・更新時のサーバー側サニタイズ、64KB 上限、厳格な CSP を適用する | NFR-006 |

## 全体図
```mermaid
flowchart LR
  N1[NFR-001/002 起動1秒・応答50ms] --> S[iconkit サーバー]
  N2[NFR-003 検索1,500トークン以内] --> S
  N3[NFR-005/006 認証フェイルセーフ・サニタイズ・CSP] --> S
  N4[NFR-007 SQLite WAL 単一ファイル永続化] --> S
```
見てほしいところ：高速応答（SQLite インメモリ/高速読込）と安全性（フェイルセーフ認証・SVG サニタイズ・CSP）の両方を 1 プロセス内で完結させます。

## 要点
- [性能要件（NFR-001〜004）](#詳細)：起動 1 秒・p95 50ms・検索 1,500 トークン以内・5,000 件まで快適動作
- [セキュリティ（NFR-005〜006）](#詳細)：非ローカル認証必須、SVG サニタイズ、CSP
- [運用・互換性（NFR-007〜012）](#詳細)：WAL モード、Node.js 22.13+、Streamable HTTP MCP、アクセシビリティ

---

## 詳細

| ID | カテゴリ | 要件 | 目標値 | 根拠 |
|---|---|---|---|---|
| NFR-001 | 性能 | サーバー起動時間 | DB 初期化を含め 1 秒以内 | `systemd` 再起動時にすぐ復帰させるため |
| NFR-002 | 性能 | MCP / REST API 応答時間 | 1,000 件時点で p95 50ms 以内 | 会話や Web UI 操作のテンポを損なわないため |
| NFR-003 | 性能 | `search_icons` 1 回の応答量 | 既定 20 件で 1,500 トークン以内 | SVG 本体を除外し、文字数上限（説明 120 字・`useWhen` 5 件）を設ける（REQ-003） |
| NFR-004 | 性能・拡張性 | 収容アイコン数上限 | 5,000 件まで NFR-002 を維持 | 個人アセット集の想定規模を十分上回る水準 |
| NFR-005 | セキュリティ | 待ち受けと認証フェイルセーフ | `ICONKIT_TOKEN` 未設定時は `127.0.0.1` / `::1` のみ起動可。外部待ち受け時未設定は起動拒否（exit 1）。ログイン API は連続失敗時レート制限（1 分 10 回超で 429） | 書き込み可能な個人サーバーの誤公開防止（REQ-010） |
| NFR-006 | セキュリティ | SVG 入力保護と Web UI CSP | SVG 上限 64KB（65,536B）、`register_icon`/REST 双方で危険要素除去。Web UI は `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; object-src 'none'` 相当の CSP を送出 | SVG 経由の XSS・DoS 防止（REQ-009, R-02） |
| NFR-007 | 運用・保守 | データ永続性とバックアップ | SQLite WAL モード（`synchronous = NORMAL`）、単一ファイル `data/iconkit.db`（オンラインバックアップ `VACUUM INTO` 可能） | 読み書き整合性とバックアップ容易性（ADR-012） |
| NFR-008 | 運用・保守 | テレメトリ・外部通信 | 実行時の外部通信 0 回、テレメトリ送信 0 件 | 個人サーバーの独立性と機密保持 |
| NFR-009 | 互換性 | 実行環境 | Node.js 22.13 以上（`ikki-server` 稼働中 v26.14.0）、Linux（開発環境は macOS / Windows WSL も可） | 標準 `node:sqlite`・`Intl.Segmenter` 利用のため（ADR-002） |
| NFR-010 | 互換性 | MCP プロトコル | `@modelcontextprotocol/sdk` の Streamable HTTP（`POST /mcp`、ステートレス）準拠 | 主要エージェントの HTTP MCP 対応に合わせる（REQ-006） |
| NFR-011 | ユーザビリティ | Web UI 操作性・アクセシビリティ | カード最小クリック領域 44px 四方以上、SVG は既定 `aria-hidden="true"`、キーボードのみで検索・プレビュー・コピー操作可 | 大量閲覧時の操作性とスクリーンリーダー配慮 |
| NFR-012 | コスト | 追加インフラ費用 | 0 円（既存の `ikki-server` に常駐） | 外部 DB・クラウドホスティング不要 |

## 対象外のカテゴリ
- 大規模冗長構成・マルチリージョン可用性：単一 `ikki-server` 常駐の個人ツールのため対象外（`systemd` による自動再起動で対応）。
- 個人情報保護法対応：ユーザー個人情報・アカウント群を持たないため対象外。

## NFR とアーキテクチャの対応
| NFR | 実現手段 | 参照 |
|---|---|---|
| NFR-001, NFR-002, NFR-004 | `node:sqlite` WAL モード＋検索用メタデータ軽量キャッシュ、HTTP ルーティングに `Hono` | [07_architecture.md](07_architecture.md), [08_database.md](08_database.md) |
| NFR-003 | `search_icons` から `svg` 列を除外し、`get_icon(ids)` で一括取得 | [09_api.md](09_api.md), [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md) |
| NFR-005, NFR-006 | `AuthMiddleware`（タイミングセーフ比較・フェイルセーフ・ログイン制限）＋ `SvgSanitizer`＋ CSP ヘッダー | [04_functional_spec.md](04_functional_spec.md), [07_architecture.md](07_architecture.md) |

## このドキュメントで決まったこと
- [ADR-002](adr/ADR-002-typescript.md)（改訂）：Node.js 22.13+（稼働環境 v26.14.0）
- [ADR-012](adr/ADR-012-sqlite-single-file-storage.md)：`node:sqlite` WAL モード永続化
- D-09, D-26, D-27：定石数値、フェイルセーフ認証、64KB・サニタイズ・CSP
