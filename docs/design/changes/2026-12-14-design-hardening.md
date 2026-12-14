# 変更：詳細設計の詰め — 安全性・データ整合性・運用（v0.3 → v0.4、2026-12-14）
> **3行で**：v0.3 の方針はそのままに、実装に入ると詰まる・事故になる箇所を 22 件の決定（D-29〜D-50）と ADR 2 件で埋めた ／ 拒否リスト式サニタイズの列挙漏れ、無認証ローカルモードへの CSRF・DNS リバインディング、`sourceType` の意味の揺れ、更新消失、バックアップ不在などが残っていたため ／ 実装者がそのまま着手できる粒度（許可リスト・照合規則・エラーコード・ディレクトリ構成・テスト観点）になった

## 🧭 判断してほしいこと
なし。v0.4 で出した論点はすべておすすめどおりに決定した。
- Q-01（Web UI の初期並び順）→ 更新日時が新しい順（D-29）
- Q-02（他 PC からの接続経路）→ `tailscale serve`（tailnet 内 HTTPS）＋`ICONKIT_TOKEN`（D-49）
- Q-03（MCP から確認済みアイコンの上書き・削除）→ できない。AI 未確認分のみ可（D-50）

## v0.3 で見つかった問題と対応
| # | 問題 | 影響 | 対応 |
|---|---|---|---|
| 1 | サニタイズが拒否リスト＋自前の軽量パーサー | `<animate attributeName="href">`・`<set>`・`<use href="data:">` 等の列挙漏れがそのまま XSS | 構文木＋許可リスト（ADR-013, D-30） |
| 2 | `<style>` 要素と内部 ID をそのままインライン表示 | 1 つのアイコンのスタイルがページ全体に漏れる。グラデーション ID が他アイコンと衝突 | `<style>` 拒否・ID 付け替え（D-31, D-32） |
| 3 | 無認証ローカルモードに Origin / Host 検証がない | 開いた外部サイトから CSRF・DNS リバインディングで書き込み・削除される。ローカルプロキシ（`tailscale serve` 等）経由で無認証公開される | RequestGuard（ADR-014, D-33） |
| 4 | Cookie の中身が「署名/HMAC またはハッシュ一致」と未確定 | 実装者ごとに安全性がばらつく | HMAC 署名・30 日・トークン変更で全失効（D-34） |
| 5 | Web 編集で `sourceType` が `mcp`→`web` に変わる（状態遷移図） | 「誰が作ったか」と「確認済みか」が混ざり、R-01 対策のフィルタが機能しない | `source_type` 不変＋`needs_review`（D-35） |
| 6 | 同時更新の扱いがない | Web 編集中に AI が上書きすると片方が黙って消える | 楽観ロック `STALE_WRITE`（D-36） |
| 7 | 物理削除なのにバックアップが手動（しかも `sqlite3` CLI 前提） | AI の誤削除から戻せない | 自動バックアップ 14 世代（D-38, FR-010） |
| 8 | Tailscale の `http://` 経由では `navigator.clipboard` が使えない | 他 PC から「1 クリックコピー」が動かない | フォールバック＋Q-02 を HTTPS 前提に更新（D-42） |
| 9 | `get_icon` 20 件 × 64KB で最大 1.3MB | AI のコンテキストを溢れさせる | `svgBytes` 公開・合計 256KB 上限（D-40） |
| 10 | 検索の加点が同一トークンで複数フィールドに二重加算され、毎回 DB 全件読込 | 順位の歪みと 5,000 件時の性能 | 最重一致 1 つのみ加点・メモリ索引（D-39） |
| 11 | ループバックの定義が FR-001（`localhost` 含む）と NFR-005（含まない）でずれ | 実装とテストが食い違う | 3 つに統一（D-47） |
| 12 | DB 定義表と DDL で既定値・列数が不一致、マイグレーション方針なし | スキーマ変更時に壊れる | DDL を正に整理、`STRICT`・`user_version`（D-44） |
| 13 | ID の変更手段がなく、日本語ファイル名の D&D で不正 ID ができる | 命名を後から直せない | PATCH で ID 変更、提案規則を明文化（D-37, D-48） |
| 14 | 一括登録の応答が「207 または 200」、トランザクション単位が未定 | 実装が決められない | 常に 200・項目ごとに独立コミット |

## 差分
| ドキュメント | 節 / ID | 種別 | 変更前 → 変更後（1行） |
|---|---|---|---|
| 00_overview | Q/R, 用語, D-27〜D-50, トレーサビリティ | 変更・追加 | Q-01〜Q-03 解決、要確認・楽観ロックの用語、22 件の決定、REQ-017 |
| 01_requirements | REQ-004, REQ-010, REQ-017 | 変更・追加 | MCP の権限範囲、ブラウザ経由攻撃の防止、復旧要件（Should） |
| 02_user_stories | US-004〜US-006 | 変更 | 要確認・`STALE_WRITE`・`FORBIDDEN`・403 の受け入れ基準を追加 |
| 03_use_cases | UC-002〜UC-005 | 変更 | `needsReview`、E3 `FORBIDDEN`、`STALE_WRITE`、`untitled-N`、403 例外 |
| 04_functional_spec | FR-001〜FR-010 | 変更・追加 | RequestGuard、検索照合規則の確定、上書き判定、ID 提案規則、FR-010 自動バックアップ |
| 05_non_functional | NFR-002, 005〜007, 013, 014 | 変更・追加 | 一括登録の性能、トークン長、CSP 具体化、自動バックアップ、Host/Origin、ログ |
| 06_ux_design | SCR-001 | 変更 | 要確認トグル・バッジ・確認済みボタン、警告表示、`STALE_WRITE` 時の挙動、URL 状態保持 |
| 07_architecture | コンポーネント, スタック, 構成 | 変更・追加 | `RequestGuard`・`IconService`・`BackupScheduler`、`htmlparser2`、ディレクトリ構成 |
| 08_database | TBL-001, TBL-002, DDL, サニタイズ規則 | 変更 | `svg_bytes`・`needs_review` 追加、`STRICT`・`ON UPDATE CASCADE`、許可リスト全文、警告、バックアップ |
| 09_api | 共通仕様, API-001〜012 | 変更・追加 | ステートレス JSON 応答、エラー 10 種、`svgBytes`、256KB 上限、`warnings[]`、楽観ロック、API-012 |
| 10_diagrams | UC-002, UC-003/004, UC-005, 状態遷移 | 変更・追加 | `FORBIDDEN` 分岐、RequestGuard、要確認⇄確認済み、楽観ロックのシーケンス |
| 11_tech_spec | 全体 | 変更 | 上記の統合、systemd ユニット例、npm scripts、攻撃 SVG フィクスチャを含むテスト方針 |

## 影響範囲
```mermaid
flowchart LR
  ADR13[ADR-013 許可リスト] --> FR6[FR-006] --> TBL1[TBL-001 svg / svg_bytes]
  ADR14[ADR-014 Host/Origin] --> FR1[FR-001 RequestGuard] --> ALL[API-001〜012]
  D35[D-35 needs_review] --> FR4[FR-004/005/008] --> API12[API-003/005/009/012] --> SCR1[SCR-001 要確認]
  D36[D-36 楽観ロック] --> API9[API-009/012]
  D38[D-38 自動バックアップ] --> FR10[FR-010] --> REQ17[REQ-017]
```
- 影響を受けるが方針は変えていないもの：ADR-009（1 プロセス構成）、ADR-010（空から開始）、ADR-011（5 ツール構成。サニタイズ方式のみ ADR-013 で更新）、ADR-012（SQLite）。

## 関連
- ADR：[ADR-013](../adr/ADR-013-allowlist-svg-sanitizer.md)、[ADR-014](../adr/ADR-014-request-origin-protection.md)
