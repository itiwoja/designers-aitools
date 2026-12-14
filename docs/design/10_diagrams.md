# 10. ER 図 / シーケンス図 / 状態遷移図
- プロジェクト：iconkit ／ 版数：v0.4（2026-12-14） ／ インプット：[09_api.md](09_api.md)、[08_database.md](08_database.md)

> **3行で**
> 1. AI は「検索（SVG なし）→ 一括取得（UC-001）」と「作成・サニタイズ保存（UC-002）」の 2 経路でアセット集とやり取りします。
> 2. オーナーは Web UI から D&D 一括投入・詳細編集・削除（UC-003 / UC-004）を行い、同じ SQLite DB を即時更新します。
> 3. 認証は環境変数 `ICONKIT_TOKEN` と待ち受けホストの組合せで保護し、非ローカル無認証起動を構造的に防ぎます。

## 🧭 判断してほしいこと
なし

## 全体図
```mermaid
flowchart LR
  UC1[UC-001 検索・一括取得] --> DB[(SQLite: icons + icon_tags)]
  UC2[UC-002 MCP 登録・更新] -->|SVG サニタイズ| DB
  UC3[UC-003/004 Web 閲覧・D&D登録] -->|SVG サニタイズ| DB
  UC5[UC-005 起動・認証チェック] -.->|保護| UC1
  UC5 -.->|保護| UC2
  UC5 -.->|保護| UC3
```
見てほしいところ：MCP と Web UI のすべての書き込み経路がサニタイズを通って単一の SQLite DB へ合流します。

## 要点
- [ER 図](#er図)：`icons` と `icon_tags` の関係
- [UC-001](#uc-001検索して-svg-を一括取得する)：検索時 SVG 除外・取得時一括返却
- [UC-002](#uc-002ai-による-svg-登録conflict-例外)：重複保護とサニタイズ
- [UC-003 / UC-004](#uc-003--uc-004web-ui-dd-一括登録と編集削除) & [UC-005](#uc-005認証エラーとフェイルセーフ起動)
- [状態遷移図](#状態遷移図)：要確認 ⇄ 確認済み のライフサイクルと楽観ロック

---

## 詳細

## ER図
テーブル定義の詳細は [08_database.md](08_database.md#全体図) を参照してください。

## シーケンス図

### UC-001：検索して SVG を一括取得する
```mermaid
sequenceDiagram
  actor A as AI エージェント
  participant M as McpHandler (POST /mcp)
  participant S as SearchEngine
  participant D as SQLite (TBL-001/002)
  A->>M: search_icons({ query: "検索虫眼鏡" })
  M->>S: Intl.Segmenter 分割 + メモリ索引でスコア計算（DB アクセスなし）
  S-->>M: 上位候補（SVG 除外）
  M-->>A: icons[] + hint
  A->>M: get_icon({ ids: ["search", "x"] })
  M->>D: IN 句で SVG 一括取得
  D-->>M: サニタイズ済み SVG 群
  M-->>A: results[]（1回で完結）
```
見てほしいところ：検索時に SVG 本体を返さないためトークンを抑えられ、取得時は複数 ID を 1 往復で受け取れます。

### UC-002：AI による SVG 登録・`CONFLICT` 例外
```mermaid
sequenceDiagram
  actor A as AI エージェント
  participant M as McpHandler
  participant Z as SvgSanitizer
  participant D as SQLite (TBL-001/002)
  A->>M: register_icon({ id: "invoice-check", svg, overwrite: false })
  M->>Z: 64KB 検証 + 許可リスト + 内部 ID 付け替え
  alt UNSAFE_SVG（<style> 等）
    Z-->>M: エラー（reason）
    M-->>A: UNSAFE_SVG（属性への変換を案内）
  else 安全な SVG + warnings
    Z-->>M: svg, bytes, warnings
    M->>D: BEGIN IMMEDIATE・既存 ID 確認
    alt 既存あり・overwrite=false
      M-->>A: CONFLICT
    else 既存が確認済み・overwrite=true
      M-->>A: FORBIDDEN（別 ID を案内）
    else 新規 / 要確認の上書き
      M->>D: 保存（sourceType="mcp", needsReview=1）・COMMIT
      M-->>A: created / updated + warnings
    end
  end
```

### UC-003 / UC-004：Web UI D&D 一括登録と編集・削除
```mermaid
sequenceDiagram
  actor O as オーナー
  participant U as Web UI (SCR-001)
  participant R as RestHandler (/api/icons)
  participant Z as SvgSanitizer
  participant D as SQLite
  O->>U: .svg 複数ファイルを D&D
  U->>U: ファイル名から仮 ID 生成・プレビュー
  O->>U: カテゴリ確認し「一括登録」押下
  U->>R: POST /api/icons { items: [...] }
  loop 各アイテム
    R->>Z: サニタイズ・検証
    R->>D: 保存（sourceType="web"）
  end
  R-->>U: 項目別結果（成功 / 重複 / 不正SVG、項目ごとに独立コミット）
  O->>U: 「要確認」トグルで AI 登録分を確認し編集・保存
  U->>R: PATCH /api/icons/:id { expectedUpdatedAt, ... }
  R->>Z: SVG・ID 変更時は再サニタイズ
  R->>D: 楽観ロック確認・更新（needsReview=0）
```

### UC-005：認証エラーとフェイルセーフ起動
```mermaid
sequenceDiagram
  actor C as クライアント (MCP/Web)
  participant G as RequestGuard
  participant A as AuthMiddleware
  participant H as Handler
  C->>G: POST /api/icons（Origin: https://evil.example）
  G-->>C: 403 FORBIDDEN
  C->>G: POST /mcp（トークンなし or 不一致）
  G->>A: Host・Origin・Content-Type OK
  A-->>C: 401 UNAUTHORIZED
  C->>G: POST /mcp（Bearer 正しいトークン）
  G->>A: OK
  A->>H: 処理委譲
  H-->>C: 200 OK
```

## 状態遷移図
1 アセットの確認状態（`needs_review`）のライフサイクル。作成経路 `source_type` は作成時に決まり、以後この図のどの遷移でも変わらない。（D-50）
```mermaid
stateDiagram-v2
  [*] --> 要確認: register_icon（MCP 新規）
  [*] --> 確認済み: POST /api/icons（Web 新規）
  要確認 --> 要確認: register_icon（overwrite=true）
  要確認 --> 確認済み: Web で編集保存（PATCH）/ 確認済みにする
  確認済み --> 確認済み: Web で編集保存・上書き
  確認済み --> 確認済み: MCP の上書き・削除は FORBIDDEN（状態不変）
  要確認 --> [*]: delete_icon（MCP）/ DELETE（Web）
  確認済み --> [*]: DELETE（Web のみ）
```
見てほしいところ：AI が触れるのは「要確認」のものだけで、オーナーが一度確認したアセットは Web UI からしか変わりません。

### UC-003：楽観ロックによる同時更新の検出
```mermaid
sequenceDiagram
  actor O as オーナー（Web UI）
  actor A as AI エージェント
  participant S as iconkit
  O->>S: GET /api/icons（invoice-check, updatedAt=T1）
  A->>S: register_icon(invoice-check, overwrite=true)
  S-->>A: updated（updatedAt=T2）
  O->>S: PATCH /api/icons/invoice-check { expectedUpdatedAt: T1, description }
  S-->>O: 409 STALE_WRITE + 最新 icon（T2）
  O->>S: 差分を確認して再保存 { expectedUpdatedAt: T2, ... }
  S-->>O: 200（needsReview=false）
```

## このドキュメントで決まったこと
- なし（[03_use_cases.md](03_use_cases.md)〜[09_api.md](09_api.md) のフローを可視化）
