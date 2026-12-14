# 10. ER 図 / シーケンス図 / 状態遷移図
- プロジェクト：iconkit ／ 版数：v0.3（2026-12-14） ／ インプット：[09_api.md](09_api.md)、[08_database.md](08_database.md)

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
- [状態遷移図](#状態遷移図)：アセットの登録経路状態とサーバー認証状態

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
  M->>D: 全メタデータ＋タグ読込
  M->>S: Intl.Segmenter 分割 + 重み付きスコア計算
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
  M->>D: 既存 ID 確認
  alt 既に同じ ID が存在
    D-->>M: 既存あり
    M-->>A: CONFLICT エラー（overwrite: true を案内）
  else 新規（または overwrite: true）
    M->>Z: 64KB 検証 + 危険要素除去 + aria-hidden 付与
    Z-->>M: 安全な SVG
    M->>D: トランザクション保存（sourceType="mcp"）
    M-->>A: status="created"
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
  R-->>U: 項目別結果（成功 / 重複 / 不正SVG）
  O->>U: AI 登録分を確認し編集・保存
  U->>R: PATCH /api/icons/:id
  R->>Z: SVG 変更時は再サニタイズ
  R->>D: 更新
```

### UC-005：認証エラーとフェイルセーフ起動
```mermaid
sequenceDiagram
  actor C as クライアント (MCP/Web)
  participant A as AuthMiddleware
  participant H as Handler
  C->>A: POST /mcp（トークンなし or 不一致）
  A-->>C: 401 UNAUTHORIZED
  C->>A: POST /mcp（Bearer 正しいトークン）
  A->>H: 処理委譲
  H-->>C: 200 OK
```

## 状態遷移図
サーバー上の 1 アセットのライフサイクル（作成経路と更新・削除）。
```mermaid
stateDiagram-v2
  [*] --> AI登録済み_mcp: register_icon (MCP)
  [*] --> オーナー登録済み_web: POST /api/icons (Web D&D/単体)
  AI登録済み_mcp --> AI登録済み_mcp: register_icon (overwrite=true)
  AI登録済み_mcp --> 確認編集済み_web: Web UI で確認・編集 (PATCH)
  オーナー登録済み_web --> 確認編集済み_web: Web UI で編集 (PATCH)
  確認編集済み_web --> AI登録済み_mcp: register_icon (overwrite=true)
  AI登録済み_mcp --> [*]: delete_icon / DELETE
  オーナー登録済み_web --> [*]: delete_icon / DELETE
  確認編集済み_web --> [*]: delete_icon / DELETE
```
見てほしいところ：AI が登録した直後は `mcp` 状態として Web UI で絞り込み確認でき、オーナーが編集すると `web` 状態へ移る（任意で再上書き可）シンプルで追いやすい構造です。

## このドキュメントで決まったこと
- なし（[03_use_cases.md](03_use_cases.md)〜[09_api.md](09_api.md) のフローを可視化）
