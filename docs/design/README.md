# iconkit 設計書
> **3行で**：`ikki-server` に常駐し、フロント開発で使う SVG アイコンを空の状態から貯めて検索・取得・登録できる自分専用アセット集サーバー ／ Streamable HTTP MCP（読み書き 5 ツール）と同居 Web 管理 UI が単一の SQLite DB を共有 ／ npm 配布・外部セット自動取込・マルチユーザー・本番 CDN 配信はやらない

## 🧭 判断してほしいこと（全ドキュメントから集約）
| # | 種類 | 論点 | おすすめ | 決まらないと止まるもの | 詳細 |
|---|---|---|---|---|---|
| Q-01 | 未決 | Web UI の初期並び順 | A: 更新日時が新しい順 | SCR-001, API-007 | [06](06_ux_design.md), [09](09_api.md) |
| Q-02 | トレードオフ | 他 PC からの接続経路 | A: Tailscale 等のプライベート網＋`ICONKIT_TOKEN` | NFR-005 | [05](05_non_functional.md), [07](07_architecture.md) |
| R-01 | リスク | AI がアセット集を使わず絵文字・自作 SVG を使う、または無確認で登録する | ツール説明で検索優先・確認後登録を明記し、Web UI に `mcp` フィルタを設ける | FR-002, FR-004, API-001, API-003 | [04](04_functional_spec.md), [09](09_api.md) |
| R-02 | リスク | 不正な SVG による Web UI 上の XSS や DB 肥大化 | サーバー側 SVG サニタイズ、64KB 上限、厳格な CSP を適用する | FR-006, NFR-006 | [05](05_non_functional.md), [08](08_database.md) |

## 全体図（C4 レベル1：コンテキスト）
```mermaid
flowchart LR
  Owner([オーナー]) -->|Web UI 閲覧・D&D登録・整理| S[iconkit サーバー<br>ikki-server 常駐]
  Agent([AI エージェント]) -->|Streamable HTTP MCP<br>検索・一括取得・登録・削除| S
```
見てほしいところ：外部ネットワークや外部 DB を使わず、`ikki-server` 上の 1 プロセスと `data/iconkit.db` で完結します。

## 読む順番
| 目的 | 読むもの | 所要 |
|---|---|---|
| 全体像だけ知りたい | この README → [11_tech_spec](11_tech_spec.md) の要約層 | 5分 |
| 何を作るか判断したい | [00](00_overview.md)（用語・決定事項） → [01](01_requirements.md) の要約層 | 10分 |
| ツール・画面を確認したい | [09_api](09_api.md) → [06_ux_design](06_ux_design.md) | 10分 |
| 実装する | [07](07_architecture.md) → [08](08_database.md) → [09](09_api.md) → [10](10_diagrams.md) | — |

## 主要な設計判断（ADR）
| ADR | 決定 | 状態 |
|---|---|---|
| [ADR-002](adr/ADR-002-typescript.md) | 言語は TypeScript（Node.js 22.13+、稼働環境 v26.14.0） | 承認（改訂） |
| [ADR-009](adr/ADR-009-self-hosted-http-mcp-server.md) | `ikki-server` 常駐の Streamable HTTP MCP＋Web UI 1 プロセス構成 | 承認（[ADR-001](adr/ADR-001-distribute-as-mcp.md)・[ADR-008](adr/ADR-008-separate-admin-scripts-from-package.md) を置換） |
| [ADR-010](adr/ADR-010-start-empty-grow-asset-library.md) | 外部取込をやめ、空から始めて登録して育てるアセット集にする | 承認（[ADR-004](adr/ADR-004-curated-by-eye.md)・[ADR-007](adr/ADR-007-permissive-sets-start-with-tabler.md) を置換） |
| [ADR-011](adr/ADR-011-svg-first-read-write-mcp.md) | 検索は SVG なし、取得は一括、登録・更新・削除も MCP 提供 | 承認（[ADR-006](adr/ADR-006-react-in-search-svg-on-demand.md) を置換） |
| [ADR-012](adr/ADR-012-sqlite-single-file-storage.md) | 永続ストアに `node:sqlite` 単一ファイルを採用 | 承認 |

## 最近の変更
- [2026-12-14 ikki-server 常駐・空から育てる自分専用 SVG アセット集へ刷新（v0.3）](changes/2026-12-14-personal-asset-server.md)
- [2026-12-14 設計レビュー反映（v0.2）](changes/2026-12-14-review-refinements.md)
- 2026-12-13 初版作成（v0.1）
