# 05. 非機能要件
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：[01_requirements.md](01_requirements.md)

> **3行で**
> 1. `ikki-server` 常駐の軽量サーバーとして、起動 1 秒以内・API/MCP 応答 p95 50ms 以内・検索 1 回 1,500 トークン以内を満たします。
> 2. 書き込み API を持つため、非ローカル待ち受け時の `ICONKIT_TOKEN` 必須化に加え、Host / Origin 検証、許可リスト方式の SVG サニタイズ、厳格な CSP を適用します。
> 3. データは SQLite（WAL モード）単一ファイルに保存して 24 時間ごとに自動バックアップし、テレメトリなし・外部通信なし・追加インフラ費用 0 円で運用します。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| R-02 | リスク | 不正な SVG による Web UI 上の XSS、スタイル・ID 衝突、DB 肥大化 | — | 許可リスト方式サニタイズ（[ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)）、64KB 上限、厳格な CSP | NFR-006 |

## 全体図
```mermaid
flowchart LR
  N1[NFR-001/002 起動1秒・応答50ms] --> S[iconkit サーバー]
  N2[NFR-003 検索1,500トークン以内] --> S
  N3[NFR-005/006 認証フェイルセーフ・Host/Origin 検証・サニタイズ・CSP] --> S
  N4[NFR-007 SQLite WAL 永続化・自動バックアップ] --> S
```
見てほしいところ：高速応答（メモリ上の検索索引＋SQLite）と安全性（フェイルセーフ認証・SVG サニタイズ・CSP）の両方を 1 プロセス内で完結させます。

## 要点
- [性能要件（NFR-001〜004）](#詳細)：起動 1 秒・p95 50ms・検索 1,500 トークン以内・5,000 件まで快適動作
- [セキュリティ（NFR-005〜006, NFR-013）](#詳細)：非ローカル認証必須、Host/Origin 検証、SVG サニタイズ、CSP
- [運用・互換性（NFR-007〜012, NFR-014）](#詳細)：WAL・自動バックアップ、Node.js 22.13+、Streamable HTTP MCP、アクセシビリティ、ログ

---

## 詳細

| ID | カテゴリ | 要件 | 目標値 | 根拠 |
|---|---|---|---|---|
| NFR-001 | 性能 | サーバー起動時間 | DB 初期化を含め 1 秒以内 | `systemd` 再起動時にすぐ復帰させるため |
| NFR-002 | 性能 | MCP / REST API 応答時間 | 1,000 件時点で p95 50ms 以内（`POST /api/icons` の 50 件一括は p95 1 秒以内） | 会話や Web UI 操作のテンポを損なわないため |
| NFR-003 | 性能 | `search_icons` 1 回の応答量 | 既定 20 件で 1,500 トークン以内 | SVG 本体を除外し、文字数上限（説明 120 字・`useWhen` 5 件）を設ける（REQ-003） |
| NFR-004 | 性能・拡張性 | 収容アイコン数上限 | 5,000 件まで NFR-002 を維持 | 個人アセット集の想定規模を十分上回る水準 |
| NFR-005 | セキュリティ | 待ち受けと認証フェイルセーフ | `ICONKIT_TOKEN` 未設定時は `127.0.0.1` / `::1` / `localhost` のみ起動可。外部待ち受け時未設定・32 文字未満は起動拒否（exit 1）。ログイン API は同一 IP の失敗 1 分 10 回超で 429。Cookie は HMAC 署名・30 日有効。他 PC からは `tailscale serve`（tailnet 内 HTTPS）経由で接続し、iconkit 自体は `127.0.0.1` 待ち受け＋`ICONKIT_TOKEN` 設定で運用する（D-49） | 書き込み可能な個人サーバーの誤公開防止（REQ-010） |
| NFR-006 | セキュリティ | SVG 入力保護と Web UI CSP | SVG 上限 64KB（65,536B）、`register_icon`/REST 双方で許可リスト方式サニタイズ（ADR-013）。Web UI は `default-src 'none'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'` を送出（`'unsafe-inline'` は SVG の `style` 属性のため） | SVG 経由の XSS・DoS 防止（REQ-009, R-02） |
| NFR-007 | 運用・保守 | データ永続性とバックアップ | SQLite WAL モード（`synchronous = NORMAL`）、単一ファイル `data/iconkit.db`。起動時と 24 時間ごとに `VACUUM INTO` で自動バックアップし 14 世代保持（RPO 24 時間） | 物理削除・AI 誤操作からの復旧（ADR-012, FR-010） |
| NFR-008 | 運用・保守 | テレメトリ・外部通信 | 実行時の外部通信 0 回、テレメトリ送信 0 件 | 個人サーバーの独立性と機密保持 |
| NFR-009 | 互換性 | 実行環境 | Node.js 22.13 以上（`ikki-server` 稼働中 v26.14.0）、Linux（開発環境は macOS / Windows WSL も可） | 標準 `node:sqlite`・`Intl.Segmenter` 利用のため（ADR-002） |
| NFR-010 | 互換性 | MCP プロトコル | `@modelcontextprotocol/sdk` の Streamable HTTP（`POST /mcp`、ステートレス）準拠 | 主要エージェントの HTTP MCP 対応に合わせる（REQ-006） |
| NFR-011 | ユーザビリティ | Web UI 操作性・アクセシビリティ | カード最小クリック領域 44px 四方以上、SVG は既定 `aria-hidden="true"`、キーボードのみで検索・プレビュー・コピー操作可 | 大量閲覧時の操作性とスクリーンリーダー配慮 |
| NFR-012 | コスト | 追加インフラ費用 | 0 円（既存の `ikki-server` に常駐） | 外部 DB・クラウドホスティング不要 |
| NFR-013 | セキュリティ | ブラウザ経由の不正リクエスト防止 | 無認証モードでは非ループバック `Host`・プロキシ系ヘッダーを 403。`Origin` 不一致を 403。書き込みは `application/json` 以外 415。CORS ヘッダーを返さない | CSRF・DNS リバインディング・ローカルプロキシ経由の誤公開防止（ADR-014） |
| NFR-014 | 運用・保守 | ログ | JSON Lines で標準出力へ。起動・エラー・認証失敗・403/415 に加え、MCP ツール呼び出しごとに `tool`・`durationMs`・`resultCount`・`ids` を記録。トークン・SVG 本体・Cookie は出さない | KPI（検索利用率・0 件率）の計測と障害調査 |

## 対象外のカテゴリ
- 大規模冗長構成・マルチリージョン可用性：単一 `ikki-server` 常駐の個人ツールのため対象外（`systemd` による自動再起動で対応）。
- 個人情報保護法対応：ユーザー個人情報・アカウント群を持たないため対象外。

## NFR とアーキテクチャの対応
| NFR | 実現手段 | 参照 |
|---|---|---|
| NFR-001, NFR-002, NFR-004 | `node:sqlite` WAL モード＋メモリ上の検索索引（書き込み時に差分反映）、HTTP ルーティングに `Hono` | [07_architecture.md](07_architecture.md), [08_database.md](08_database.md) |
| NFR-003 | `search_icons` から `svg` 列を除外し、`get_icon(ids)` で一括取得 | [09_api.md](09_api.md), [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md) |
| NFR-005, NFR-006, NFR-013 | `RequestGuard`（Host / Origin / Content-Type）＋ `AuthMiddleware`（タイミングセーフ比較・フェイルセーフ・ログイン制限）＋ `SvgSanitizer`（許可リスト）＋ CSP ヘッダー | [04_functional_spec.md](04_functional_spec.md), [07_architecture.md](07_architecture.md) |

## このドキュメントで決まったこと
- [ADR-002](adr/ADR-002-typescript.md)（改訂）：Node.js 22.13+（稼働環境 v26.14.0）
- [ADR-012](adr/ADR-012-sqlite-single-file-storage.md)：`node:sqlite` WAL モード永続化
- D-09, D-26：定石数値、フェイルセーフ認証
- [ADR-013](adr/ADR-013-allowlist-svg-sanitizer.md)、[ADR-014](adr/ADR-014-request-origin-protection.md)：許可リスト方式サニタイズ、Host / Origin 検証（NFR-006, NFR-013）
- D-38, D-46：自動バックアップ、ツール呼び出しログ
