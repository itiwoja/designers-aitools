# iconkit 設計書
> **3行で**：AI エージェントに説明付きのアイコンカタログを MCP で渡し、絵文字や自作 SVG を使わせずに済ませるツール ／ v0.1 はアイコンのみ（MIT、Tabler Icons から管理者が目で選んだもの） ／ HTTP の MCP、認証、アイコン以外の素材はやらない

## 🧭 判断してほしいこと（全ドキュメントから集約）
| # | 種類 | 論点 | おすすめ | 決まらないと止まるもの | 詳細 |
|---|---|---|---|---|---|
| Q-01 | 未決 | 説明文を日本語のみにするか、英語を併記するか | 日本語のみ（型は英語を足せる形） | TBL-003 | [01](01_requirements.md), [08](08_database.md) |
| Q-02 | 未決 | ギャラリーの初期の並び順 | 名前順 | SCR-001 | [06](06_ux_design.md) |
| Q-03 | トレードオフ | エージェントごとの登録を README の例で済ませるか、`doctor` コマンドを足すか | README の例のみ | UC-005 | [07](07_architecture.md) |
| R-01 | リスク | AI がカタログを使わず絵文字・自作 SVG を書く | ツール説明と SKILL.md に「代用せず報告する」旨を入れる | FR-006, FR-010 | [04](04_functional_spec.md) |
| R-02 | リスク | 取り込み元の改名で選択名が外れる | 取り込み版を固定し、ビルド時に未解決の名前を出す | FR-004 | [04](04_functional_spec.md) |
| R-03 | リスク | 公開前にパッケージ名 `iconkit` を取られる | 取得の準備を早めに済ませる。取られていた場合はスコープ付きに変える | FR-009 | [07](07_architecture.md) |

## 全体図（C4 レベル1：コンテキスト）
```mermaid
flowchart LR
  Admin([管理者]) -->|目で見て選ぶ| S[iconkit]
  Agent([AI エージェント]) -->|MCP stdio| S
  S -->|候補を取得| Npm[(npm レジストリ)]
  S -->|パッケージを公開| Npm
```
見てほしいところ：外部システムは npm レジストリだけです。MCP の実行中は外部と通信しません。

## 読む順番
| 目的 | 読むもの | 所要 |
|---|---|---|
| 全体像だけ知りたい | この README → [11_tech_spec](11_tech_spec.md) の要約層 | 5分 |
| 何を作るか判断したい | [00](00_overview.md)（用語・決定事項） → [01](01_requirements.md) の要約層 | 10分 |
| ツールの中身を確認したい | [09_api](09_api.md) → [04](04_functional_spec.md) の FR-006〜008 | 10分 |
| 実装する | [07](07_architecture.md) → [08](08_database.md) → [09](09_api.md) → [10](10_diagrams.md) | — |

## 主要な設計判断（ADR）
| ADR | 決定 | 状態 |
|---|---|---|
| [ADR-001](adr/ADR-001-distribute-as-mcp.md) | 配布は MCP を主とし、SKILL.md を予備に置く | 承認 |
| [ADR-002](adr/ADR-002-typescript.md) | 言語は TypeScript | 承認 |
| [ADR-003](adr/ADR-003-return-import-not-svg.md) | AI には import 文を返し、SVG は要求時のみ | 承認 |
| [ADR-004](adr/ADR-004-curated-by-eye.md) | 収録は管理者が目で見て選ぶ | 承認 |
| [ADR-005](adr/ADR-005-mit-only-tabler.md) | アイコンは MIT のセットのみ、最初は Tabler | 承認 |

## Claude判断（おすすめ）で決めた項目
- パッケージ名 `iconkit`（`designkit` は npm で取得済みのため）
- アイコン ID は `tabler.search` の形、バリアントは ID に含めない
- 説明文は日本語のみ、名前とタグからたたき台を作り管理者が確定させる
- DB を使わず JSON / JSONL / SVG ファイルで持つ
- NFR の数値（起動 1 秒、応答 50ms、検索 1 回 1,500 トークン、検索上限 50 件、説明 80 文字）

## 最近の変更
- 2026-12-13 初版作成
