# ADR-002：言語は TypeScript を採用する
- 状態：承認 ／ 日付：2026-12-13 ／ 決定者：ユーザー（提案を承認）
- 影響する ID：07_architecture.md 全体, NFR-009, NFR-010
- 改訂：2026-12-14。Node.js 20 の EOL 対応および `Intl.Segmenter` 等の標準機能活用のため動作条件を Node.js 22 LTS 以上に更新
- 改訂：2026-12-14（v0.3）。npm 配布を廃止し `ikki-server` 常駐の TypeScript / Node.js 22.13+（稼働環境 v26.14.0）サーバーへ更新

## 状況
主要エージェントすべてで使える MCP サーバーを、設定 1 行（`npx`）で配りたい。実装言語はまだ決まっていなかった。

## 決定
TypeScript（Node.js 22 LTS 以上）で実装し、npm パッケージとして配布する。

## 代替案
| 案 | 良い点 | 悪い点 | 不採用の理由 |
|---|---|---|---|
| Python | ビルドが不要。XML 操作が楽 | 配布に pip / uv が要り、エージェントごとの指定が増える。MCP の主実装が TypeScript に移っている | 「設定 1 行」の要件（US-006）で見劣りする |
| Go / Rust | 単一バイナリで起動が速い | MCP SDK や周辺ツールの親和性で TypeScript に劣り、開発が遅れる | 現時点での開発速度と配布性を優先 |

## 影響
- 技術スタックは [07_architecture.md](../07_architecture.md#技術スタック) のとおり。
- Node.js 22 LTS 以上を動作条件とする（NFR-009）。
