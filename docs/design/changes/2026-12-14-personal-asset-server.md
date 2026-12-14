# 変更：ikki-server 常駐・空から育てる自分専用 SVG アセット集へ刷新（v0.2 → v0.3、2026-12-14）
> **3行で**：`npx` 配布と Tabler 一括取込をやめ、`ikki-server` 常駐の Streamable HTTP MCP＋Web 管理 UI＋SQLite 構成に刷新 ／ 複数案件で SVG アセットを共有し、空の状態から「探して使う・作って登録する」を循環させるため ／ クライアント側導入不要で読み書き両対応になり、AI・Web 双方の登録 SVG を安全に一元管理できる

## 🧭 判断してほしいこと
| # | 種類 | 論点 | おすすめ | 決まらないと止まるもの | 詳細 |
|---|---|---|---|---|---|
| Q-01 | 未決 | Web UI の初期並び順 | A: 更新日時が新しい順 | SCR-001, API-007 | [06](../06_ux_design.md), [09](../09_api.md) |
| Q-02 | トレードオフ | 他 PC からの接続経路 | A: Tailscale 等のプライベート網＋`ICONKIT_TOKEN` | NFR-005 | [05](../05_non_functional.md), [07](../07_architecture.md) |
| R-01 | リスク | AI の絵文字・自作 SVG 使用や無確認登録 | ツール説明で検索優先・確認後登録を明記＋Web UI に `mcp` フィルタ | FR-002, FR-004, API-001, API-003 | [04](../04_functional_spec.md), [09](../09_api.md) |
| R-02 | リスク | 不正 SVG による Web UI 上の XSS や DB 肥大化 | サーバー側サニタイズ、64KB 上限、厳格な CSP | FR-006, NFR-006 | [05](../05_non_functional.md), [08](../08_database.md) |

## 差分
| ドキュメント | 節 / ID | 種別 | 変更前 → 変更後（1行） |
|---|---|---|---|
| 00_overview | D-20〜D-28, 用語, 表 | 変更・追加 | 自分専用サーバー・空開始・SQLite・読み書き MCP の決定事項とトレーサビリティを全面更新 |
| 01_requirements | REQ-001〜REQ-016 | 変更 | npm 配布・Tabler 取込を Won't（REQ-013, 014）へ移し、HTTP MCP 登録・Web D&D・認証を Must 化 |
| 02_user_stories | US-001〜US-006 | 変更 | 3 者から「オーナー」「AI エージェント」の 2 者に整理し、SVG 取得・登録・Web 管理へ更新 |
| 03_use_cases | UC-001〜UC-005 | 変更 | ビルド/選定フローを廃止し、検索取得・AI 登録・Web 整理/D&D 一括投入・常駐認証フローへ更新 |
| 04_functional_spec | FR-001〜FR-009 | 変更 | `scripts/` 機能を廃止し、Streamable HTTP 認証・MCP 5 ツール・SVG サニタイズ・Web UI を定義 |
| 05_non_functional | NFR-001〜NFR-012 | 変更 | `npx` 配布制限を廃止し、フェイルセーフ認証・CSP・SQLite WAL 永続化・Node 22.13+ を定義 |
| 06_ux_design | SCR-001, SCR-002 | 変更・追加 | 開発ギャラリーを Web 管理 UI（`/`）に刷新し、コピー・複数 D&D・AI 登録確認・`/login` を追加 |
| 07_architecture | 全体・技術スタック | 変更 | `tsdown`/CLI を外し、`Hono` + `@modelcontextprotocol/sdk` + `node:sqlite` の 1 プロセス常駐構成へ更新 |
| 08_database | TBL-001, TBL-002 | 変更 | JSONL/JSON 群を廃止し、SQLite の `icons`・`icon_tags` 2 テーブル＋サニタイズ規則を定義 |
| 09_api | API-001〜API-011 | 変更・追加 | `reactNames` を廃止。MCP 5 ツール（`register_icon`・`delete_icon` 追加）と REST 6 API を定義 |
| 10_diagrams | シーケンス・状態遷移 | 変更 | 検索→一括取得・AI 登録（CONFLICT）・D&D 一括登録・認証エラー・`mcp`/`web` 状態遷移へ更新 |
| 11_tech_spec | 全体 | 変更 | `01`〜`10` の統合（環境変数 `HOST`/`PORT`/`ICONKIT_DB_PATH`/`ICONKIT_TOKEN`、HTTP MCP 設定例） |

## 影響範囲
```mermaid
flowchart LR
  ADR9[ADR-009 常駐HTTP MCP+Web] --> FR1[FR-001/007〜009] --> API_REST[API-006〜011]
  ADR10[ADR-010 空から開始] --> REQ11[REQ-011/014] --> UC2[UC-002/004]
  ADR11[ADR-011 SVGファースト読み書き] --> FR2[FR-002〜006] --> API_MCP[API-001〜005]
  ADR12[ADR-012 node:sqlite] --> TBL[TBL-001/002]
```
- 影響を受けるが履歴として残したもの：`ADR-001`, `ADR-004`, `ADR-006`, `ADR-007`, `ADR-008`（状態を「置き換え済み」に更新して保持）。

## 関連
- ADR：[ADR-009](../adr/ADR-009-self-hosted-http-mcp-server.md)、[ADR-010](../adr/ADR-010-start-empty-grow-asset-library.md)、[ADR-011](../adr/ADR-011-svg-first-read-write-mcp.md)、[ADR-012](../adr/ADR-012-sqlite-single-file-storage.md)（および [ADR-002](../adr/ADR-002-typescript.md) 改訂）
