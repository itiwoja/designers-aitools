# 11. 技術仕様書
- プロジェクト：iconkit ／ 版数：v0.1（2026-12-13） ／ インプット：[01](01_requirements.md)〜[10](10_diagrams.md)

> **3行で**
> 1. iconkit は、管理者が目で選んだアイコンを説明付きのカタログにし、MCP の 3 ツールで AI に渡す npm パッケージです。
> 2. TypeScript / Node.js 20 で作り、DB もサーバーも持たず、`npx -y iconkit mcp` で起動します。MCP を設定できない環境向けに、同じパッケージの CLI `iconkit search` / `iconkit get` と、その使い方を書いた SKILL.md を同梱します。
> 3. v0.1 はアイコン（MIT、Tabler）のみ。HTTP の MCP、認証、アイコン以外の素材は対象外です。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | おすすめ | 決まらないと止まるもの | 詳細 |
|---|---|---|---|---|---|
| Q-01 | 未決 | 説明文を日本語のみにするか、英語を併記するか | 日本語のみ（型は英語を足せる形） | TBL-003 | [01](01_requirements.md), [08](08_database.md) |
| Q-02 | 未決 | ギャラリーの初期の並び順 | 名前順 | SCR-001 | [06](06_ux_design.md) |
| Q-03 | トレードオフ | エージェントごとの登録を README の例で済ませるか、`doctor` コマンドを足すか | README の例のみ | UC-005 | [07](07_architecture.md) |
| R-01 | リスク | AI がカタログを使わず絵文字・自作 SVG を書く | ツール説明と SKILL.md に「代用せず報告する」旨を入れる | FR-006, FR-010 | [04](04_functional_spec.md) |
| R-02 | リスク | 取り込み元の改名で選択名が外れる | 取り込み版を固定し、ビルド時に未解決の名前を出す | FR-004 | [04](04_functional_spec.md) |
| R-03 | リスク | 公開前にパッケージ名 `iconkit` を取られる | 公開までに取得の準備を済ませる。取られていた場合はスコープ付きに変える | FR-009 | [07](07_architecture.md) |

## 全体図
```mermaid
flowchart LR
  Admin([管理者]) -->|import / gallery / build| CLI[iconkit CLI]
  CLI --> D[(dist/ カタログ・SVG・ギャラリー・SKILL)]
  Agent([AI エージェント]) -->|stdio| MCP[iconkit MCP]
  D --> MCP
  D -->|npx 公開| Npm[(npm)]
  Npm -->|npx -y iconkit mcp| MCP
```
見てほしいところ：左から右へ「作って、公開して、使う」の一方向です。

## 要点
- [1. 概要](#1-概要目的スコープ対象読者)：目的と読者
- [2. システム全体像](#2-システム全体像)：技術スタックの要約
- [5. インターフェース](#5-インターフェース)：MCP の 3 ツール
- [10. 環境・設定](#10-環境設定)：環境変数なし、コマンド 4 種
- [13. 未決事項](#13-未決事項claude判断おまかせで決めた項目)：Q と Claude 判断の一覧

---

## 詳細

## 1. 概要（目的・スコープ・対象読者）
- 目的：AI エージェントが UI を作るとき、絵文字や自作 SVG を使わず、説明付きのカタログからアイコンを選んで import 文だけで参照できるようにする。
- スコープ：アイコンの取り込み、目視での選定、カタログ生成、MCP での提供、SKILL.md の生成。
- 対象読者：実装する開発者（1 名）、カタログを管理する管理者。

## 2. システム全体像（アーキテクチャ図・技術スタック要約）
- 構成：1 パッケージ内の CLI（`import` / `gallery` / `build` / `mcp`）と、ブラウザーで動くギャラリー。
- 技術：TypeScript、Node.js 20 以上、`@modelcontextprotocol/sdk`、zod、svgo、tsup、vitest。フレームワークなし、DB なし。
- 詳細：[07_architecture.md](07_architecture.md)。

## 3. 機能概要（FR一覧と優先度）
| FR | 機能 | 優先度 |
|---|---|---|
| FR-001 | 候補の取り込み（Tabler、MIT 確認つき） | Must |
| FR-002 | ギャラリーの生成 | Must |
| FR-003 | 選択の保存とエクスポート | Must |
| FR-004 | カタログのビルド（正規化・ID 付与） | Must |
| FR-005 | 説明メタデータの管理 | Must |
| FR-006 | `search_icons` | Must |
| FR-007 | `get_icon` | Must |
| FR-008 | `list_categories` | Should |
| FR-009 | MCP サーバーの起動 | Must |
| FR-010 | SKILL.md の生成 | Should |
| FR-011 | ライセンス表記 | Must |
| FR-012 | CLI での検索・取得（`search` / `get`） | Should |

詳細：[04_functional_spec.md](04_functional_spec.md#機能一覧)。

## 4. データモデル（ER図・主要テーブル要約）
- ファイルのみ。入力は `selection.json`（TBL-004）と `descriptions.json`（TBL-003）、成果物は `catalog.jsonl`（TBL-001）と SVG。
- アイコン ID は `tabler.search`。バリアントは ID に含めない。
- 詳細：[08_database.md](08_database.md)。

## 5. インターフェース（API一覧・外部連携）
| API | ツール | 役割 |
|---|---|---|
| API-001 | `search_icons` | 用途の語で探す。SVG なし、既定 20 件 |
| API-002 | `get_icon` | `react` / `svg` / `html` の形式で取得 |
| API-003 | `list_categories` | カテゴリと件数 |

- トランスポートは stdio のみ。外部連携は npm レジストリ（ビルド時のみ）。
- 詳細：[09_api.md](09_api.md)。

## 6. 画面構成（画面遷移図・画面一覧）
- 画面は SCR-001 ギャラリーのみ。遷移なし。
- 詳細：[06_ux_design.md](06_ux_design.md)。

## 7. 非機能要件への対応方針（NFRごとの実現手段）
| NFR | 手段 |
|---|---|
| 起動 1 秒以内・応答 50ms 以内 | JSONL を一括読み込みし、メモリ上で部分一致検索 |
| 検索 1 回 1,500 トークン以内 | SVG・全タグを応答から除く。説明 80 文字・使う場面 3 件までをビルド時に検証 |
| オフライン動作 | カタログをパッケージに同梱 |
| ライセンス | 本体 MIT、アイコンは MIT のみ、`THIRD-PARTY-NOTICES.md` 同梱 |

詳細：[05_non_functional.md](05_non_functional.md#nfr-とアーキテクチャの対応)。

## 8. セキュリティ設計（認証・認可・入力検証・秘密情報管理・個人情報）
- 認証・認可：なし。stdio のみで待ち受け、ポートを開かない。
- 入力検証：ツール引数は zod で検証し、不正値は `INVALID_ARGUMENT`。
- 秘密情報・個人情報：扱わない。テレメトリも無し。

## 9. エラーハンドリング・ログ・監視
- MCP のエラーは tool result の `isError` と共通 JSON（`code` / `message` / `suggestions`）で返す。
- CLI のエラーは標準エラー出力に理由を出し、非 0 で終了する。ビルドの未解決名・未確認 ID は標準出力に一覧で出す。
- ログは標準エラー出力のみ。監視は行わない。

## 10. 環境・設定（環境変数一覧・環境差分）
- 環境変数：なし。
- コマンド:

  | コマンド | 役割 | 主な出力 |
  |---|---|---|
  | `iconkit import` | 候補の取得・展開 | `candidates/tabler/`、`iconkit.lock.json` |
  | `iconkit gallery` | ギャラリーの生成 | `dist/gallery/index.html` |
  | `iconkit build` | カタログ・SKILL.md・NOTICES の生成 | `dist/catalog.jsonl`、`dist/icons/`、`dist/skill/`、`THIRD-PARTY-NOTICES.md` |
  | `iconkit mcp` | MCP サーバーの起動 | stdio の JSON-RPC |
  | `iconkit search <語>` | 予備の検索。API-001 と同じ処理・同じ JSON | 標準出力の JSON |
  | `iconkit get <id>` | 予備の取得。API-002 と同じ処理・同じ JSON | 標準出力の JSON |

- エージェントの設定例（`npx -y iconkit mcp` を登録する）。README に同じ内容を載せる。頻繁に使う場合は `npm i -g iconkit` で入れ、`command` を `iconkit` にすることも案内する。

  | エージェント | 設定先 | 記述 |
  |---|---|---|
  | Claude Code | `.mcp.json` または `claude mcp add` | `"iconkit": { "command": "npx", "args": ["-y", "iconkit", "mcp"] }` |
  | Codex | `~/.codex/config.toml` | `[mcp_servers.iconkit]` に `command = "npx"`、`args = ["-y", "iconkit", "mcp"]` |
  | pi | `~/.pi/agent/mcp.json` | `"iconkit": { "command": "npx", "args": ["-y", "iconkit", "mcp"] }` |
  | OpenCode | `opencode.json` の `mcp` | `"iconkit": { "type": "local", "command": ["npx", "-y", "iconkit", "mcp"] }` |

  記述形式は各エージェントの版によって変わる可能性があるため、実装時に最新の公式文書で確認する。

## 11. テスト方針（テストレベルと観点のみ）
- 単体テスト（vitest）: 一致点の計算と並び順、クエリ分割、SVG 正規化、ID の生成、説明の文字数検証。
- 結合テスト: MCP SDK のクライアントで stdio 接続し、3 ツールの成功・エラーを確認する。
- ビルドの確認: `selection.json` に不正な名前を入れてビルドが失敗すること、未確認 ID が列挙されること。
- ギャラリーの確認: 主要ブラウザーで選択の保持とエクスポートを手動で確かめる。

## 12. リスクと対策
| # | リスク | 対策 | 参照 |
|---|---|---|---|
| R-01 | AI がカタログを使わず絵文字・自作 SVG を書く | ツール説明と SKILL.md に「代用せず報告する」旨を明記 | FR-006, FR-010 |
| R-02 | 取り込み元の改名で選択名が外れる | 取り込み版を固定し、ビルド時に未解決の名前を出す | FR-004, BR-04 |
| R-03 | 公開前にパッケージ名を取られる | 取得の準備を早めに済ませる。取られていた場合はスコープ付きに変える | D-07 |

## 13. 未決事項・Claude判断（おまかせ）で決めた項目
- 未決：Q-01（説明文の言語）、Q-02（ギャラリーの並び順）、Q-03（登録補助コマンドの有無）。
- Claude 判断：D-07（パッケージ名 `iconkit`）、D-08（ID の形）、D-10（説明は日本語のみ）、D-11（説明はたたき台から確定）、D-12（DB を使わない）、D-13（設計書の置き場所）。一覧は [00_overview.md の決定事項ログ](00_overview.md#決定事項ログ)。
- 数値（NFR の目標値、検索の上限、説明の長さ）は D-09 により定石で決めた。

## 14. 参照ドキュメント
- [00_overview.md](00_overview.md)（用語・決定事項・トレーサビリティ）
- [01_requirements.md](01_requirements.md) / [02_user_stories.md](02_user_stories.md) / [03_use_cases.md](03_use_cases.md)
- [04_functional_spec.md](04_functional_spec.md) / [05_non_functional.md](05_non_functional.md) / [06_ux_design.md](06_ux_design.md)
- [07_architecture.md](07_architecture.md) / [08_database.md](08_database.md) / [09_api.md](09_api.md) / [10_diagrams.md](10_diagrams.md)
- [adr/](adr/)（ADR-001〜005）
