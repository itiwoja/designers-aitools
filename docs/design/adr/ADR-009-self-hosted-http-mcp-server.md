# ADR-009：ikki-server 常駐の Streamable HTTP MCP ＋同居 Web UI の 1 プロセス構成にする
- 状態：承認（[ADR-001](ADR-001-distribute-as-mcp.md)・[ADR-008](ADR-008-separate-admin-scripts-from-package.md) を置き換え） ／ 日付：2026-12-14 ／ 決定者：ユーザー
- 影響する ID：REQ-001, REQ-005, REQ-006, REQ-010, REQ-013, FR-001, FR-007〜009, NFR-005, NFR-010

## 状況
不特定多数向けの npm 配布（stdio）をやめ、オーナー専用の `ikki-server` にアイコンアセットを集約し、AI からの参照・登録と Web 管理を同じサーバーで完結させたい。

## 決定
`Hono` + `@hono/node-server` 上に Streamable HTTP MCP（`POST /mcp`）と Web 管理 UI・REST API を同居させた 1 プロセス常駐サーバーとする。`ICONKIT_TOKEN` 未設定時は `127.0.0.1` のみ許可し、外部待ち受け時はトークンを必須化する。

## 代替案
| 案 | 良い点 | 悪い点 | 不採用の理由 |
|---|---|---|---|
| CLI + SKILL.md のみ（HTTP なし） | 常時コンテキスト消費ゼロ | 別 PC からの共有・SVG 登録時の引数エスケープ回避が弱い | サーバー集約と登録用途に不向き |
| stdio MCP ＋別立て管理サーバー | 既存構成に近い | 複数クライアントに配布・同期が要り DB 共有も煩雑 | 常駐サーバー 1 箇所に集約する方針に反する |

## 影響
- npm 公開・`npx` 配布・CLI 予備・`SKILL.md` 生成・`scripts/` 分離は廃止する（REQ-013）。
- 全エージェントから URL 1 行（必要に応じて Bearer Token）で同一のアセット集を参照・更新できる。
