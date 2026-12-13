# 07. システムアーキテクチャ
- プロジェクト：iconkit ／ 版数：v0.1（2026-12-13） ／ インプット：[05_non_functional.md](05_non_functional.md)、[06_ux_design.md](06_ux_design.md)

> **3行で**
> 1. 1 つの npm パッケージ `iconkit` に、CLI（取り込み・ギャラリー・ビルド）と MCP サーバーを入れます。
> 2. データベースやサーバーは持たず、ビルドで出した JSONL と SVG をパッケージに同梱します。
> 3. 言語は TypeScript、実行は Node.js 20 以上、配布は `npx` です。

## 🧭 判断してほしいこと
| # | 種類 | 論点 | 選択肢 | おすすめ（理由） | 決まらないと止まるもの |
|---|---|---|---|---|---|
| Q-03 | トレードオフ | 各エージェントの MCP 登録形式は README の例で十分か、登録を補助する `iconkit doctor` を足すか | A: README の例のみ ／ B: `doctor` コマンドを足す | A（v0.1 は 4 種類の設定例で足りる。要望が出てから足す） | UC-005 |
| R-03 | リスク | npm への初回公開前に、パッケージ名 `iconkit` を他人が取る | — | 公開までに `npm owner add` の準備を済ませ、取得後は速やかに公開する。取られていた場合はスコープ付き（`@<org>/iconkit`）に変える | FR-009 |

## 全体図
```mermaid
flowchart LR
  Admin([管理者]) -->|CLI| CLI[iconkit CLI]
  CLI -->|npm から取得| Npm[(npm レジストリ)]
  CLI -->|選択| Cur[(curated/)]
  Cur -->|ビルド| Dist[(dist/ catalog + SVG + gallery + skill)]
  Dist -->|同梱| Pkg[iconkit パッケージ]
  Pkg -->|npx| MCP[iconkit MCP サーバー]
  Agent([AI エージェント]) -->|stdio| MCP
  Admin -->|開く| Gal[SCR-001 ギャラリー]
  Dist --> Gal
```
見てほしいところ：左側でカタログを作り、右側でそれを AI に渡します。MCP サーバーは `dist/` を読むだけで、書き込みません。

## 要点
- [レベル2：コンテナ図](#レベル2コンテナ図)：CLI・ギャラリー・MCP の 3 部分
- [技術スタック](#技術スタック)：TypeScript・MCP SDK・zod。フレームワークは使わない
- [主要な設計判断](#主要な設計判断adr)：ADR-001〜005

---

## 詳細

## レベル1：コンテキスト図
```mermaid
flowchart LR
  Admin([管理者]) --> S[iconkit]
  Agent([AI エージェント]) -->|MCP stdio| S
  S -->|候補を取得| Npm[(npm レジストリ)]
  S -->|選択済みアイコンを配布| Pkg[(npm パッケージ)]
```
外部システムは npm レジストリだけです。実行時（MCP 起動後）に外部と通信する部分はありません（NFR-006）。

## レベル2：コンテナ図
```mermaid
flowchart TB
  subgraph iconkit[iconkit パッケージ]
    subgraph cli[CLI]
      C1[import 取り込み]
      C2[gallery 生成]
      C3[build ビルド]
    end
    subgraph mcp[MCP サーバー stdio]
      T1[search_icons]
      T2[get_icon]
      T3[list_categories]
    end
    Cat[(catalog.jsonl + icons/)]
    Gal[gallery/index.html]
    Skill[skill/SKILL.md]
  end
  C1 --> Cand[(candidates/)]
  C2 --> Gal
  C3 --> Cat
  C3 --> Skill
  Cat --> T1
  Cat --> T2
  Cat --> T3
```
見てほしいところ：CLI と MCP サーバーは同じ `catalog.jsonl` を境にしています。MCP 側には検索以外のロジックがありません。

## レベル3：コンポーネント図（MCP サーバー）
```mermaid
flowchart TB
  In[stdio トランスポート] --> Srv[MCP サーバー本体]
  Srv --> L[CatalogLoader 起動時に JSONL を読む]
  L --> Mem[(メモリ上の配列)]
  Srv --> Search[SearchEngine 一致点の計算]
  Srv --> Ref[CodeFormatter import 文・SVG の整形]
  Mem --> Search
  Mem --> Ref
  Mem --> Icons[(icons/ SVG)]
  Icons --> Ref
```

## 技術スタック
| レイヤー | 採用技術 | 理由 | 代替案 |
|---|---|---|---|
| 言語 | TypeScript | ADR-002 | Python、Go |
| 実行環境 | Node.js 20 以上 | 主要エージェントと同じ環境で動く。`npx` が使える | Bun、Deno |
| MCP | `@modelcontextprotocol/sdk`（TypeScript 版） | 公式。stdio トランスポートと入力スキーマの定義を備える | 自作の JSON-RPC 実装 |
| スキーマ検証 | zod | ツール引数とカタログの型を 1 か所で定義し、JSON Schema を生成できる | ajv、手持ちの検証 |
| CLI 引数 | Node.js 標準の `util.parseArgs` | 依存を増やさない | commander、citty |
| SVG 正規化 | svgo（設定は `removeAttrs` など最小限） | 定番で設定が宣言的 | 正規表現による置換 |
| ビルド | tsup（esbuild） | 単一ファイルへのバンドルが簡単で起動が速い（NFR-001） | tsc のみ、rollup |
| テスト | vitest | 検索の一致点と正規化の単体テスト、MCP の結合テスト | node:test |
| ギャラリー | HTML + CSS + TypeScript（フレームワークなし） | 1 画面で完結し、依存が要らない | React、Svelte |
| DB | なし（JSONL と SVG ファイル） | D-12 | SQLite |
| ホスティング | なし（npm レジストリへの公開のみ） | NFR-013 | Cloudflare Workers（Won't、REQ-011） |

## コンポーネント構成と責務
| コンポーネント | 責務 | 参照 |
|---|---|---|
| CLI `import` | セットを取得し `candidates/` に展開する。ライセンス確認を含む | FR-001 |
| CLI `gallery` | 候補一覧を埋め込んだ HTML と SVG を出力する | FR-002 |
| CLI `build` | 選択の解決、SVG 正規化、ID 付与、`catalog.jsonl`・SKILL.md・NOTICES の生成 | FR-004、FR-005、FR-010、FR-011 |
| CLI `mcp` | カタログを読み込み、MCP サーバーを起動する | FR-009 |
| CLI `search` / `get` | MCP を設定できない環境向けに、SearchEngine と CodeFormatter をシェルから呼び、結果を JSON で標準出力する | FR-012 |
| CatalogLoader | `catalog.jsonl` をメモリ上の配列に読む。ID と名前の索引を作る | NFR-001 |
| SearchEngine | クエリの分割、カテゴリ絞り込み、一致点の計算、並べ替え | FR-006 |
| CodeFormatter | 形式（`react` / `svg` / `html`）に応じた文字列の生成 | FR-007 |
| ギャラリー（ブラウザー内） | 絞り込み、表示設定、チェックの保存、エクスポート | FR-003、SCR-001 |

## デプロイ構成・環境
- 環境は 1 つ（ローカル PC）。stg / prod の区別はない。
- 公開は `npm publish` のみ。利用者は `npx -y iconkit mcp` で最新版を取得する。頻繁に使う場合は `npm i -g iconkit` を案内し、起動時の取得を省く。
- 開発中は `npx -y iconkit mcp` の代わりに `node dist/cli.js mcp` を使う。

## 認証・認可方式
- なし。MCP サーバーは stdio のみで、起動したプロセスの所有者だけが使える（NFR-005）。

## 外部連携
| 相手 | 用途 | とき | 障害時の挙動 |
|---|---|---|---|
| npm レジストリ | `iconkit import` での候補の取得、`npx` でのパッケージ取得 | ビルド時、初回起動時 | エラーを表示して終了。カタログ同梱のため MCP 実行中は影響なし |

## ログ・監視・エラー通知
- ログは標準エラー出力のみ（stdout は MCP の JSON-RPC に使うため）。
- 監視・通知は行わない（NFR-007）。エラーはツールの応答としてエージェントに返る。

## 主要な設計判断（ADR）
| ADR | 決定 | 状態 |
|---|---|---|
| [ADR-001](adr/ADR-001-distribute-as-mcp.md) | 配布は MCP を主とし、SKILL.md を予備に置く | 承認 |
| [ADR-002](adr/ADR-002-typescript.md) | 言語は TypeScript | 承認 |
| [ADR-003](adr/ADR-003-return-import-not-svg.md) | AI には import 文を返し、SVG は要求時のみ | 承認 |
| [ADR-004](adr/ADR-004-curated-by-eye.md) | 収録は目視で選ぶ | 承認 |
| [ADR-005](adr/ADR-005-mit-only-tabler.md) | アイコンは MIT のセットのみ、最初は Tabler | 承認 |
