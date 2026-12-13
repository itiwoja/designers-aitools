# 10. シーケンス図・状態遷移図
- プロジェクト：iconkit ／ 版数：v0.1（2026-12-13） ／ インプット：[09_api.md](09_api.md)、[08_database.md](08_database.md)

> **3行で**
> 1. 主要フローは「探して参照する」（AI）と「選んでビルドする」（管理者）の 2 系列です。
> 2. エラー時の代表は、ID が見つからない場合と、選択名が候補に無い場合です。
> 3. 状態を持つのはアイコン（候補 → 収録 → 説明確定）だけです。

## 🧭 判断してほしいこと
なし

## 全体図
```mermaid
flowchart LR
  S1[UC-001 探す] --> S2[UC-002 参照する]
  S3[UC-003 選ぶ] --> S4[UC-004 更新する]
  E1[例外: ID が無い] -.-> S2
  E2[例外: 選択名が外れる] -.-> S4
```
見てほしいところ：左の 2 つが AI の通常フロー、真ん中の 2 つが管理者の通常フローです。

## 要点
- [UC-001／UC-002](#uc-001--uc-002探して参照する)：AI の一連の呼び出し
- [UC-004](#uc-004カタログを更新する)：ビルドの順序と未解決名の検出
- [状態遷移図](#状態遷移図)：アイコンの収録状態

---

## 詳細

## ER図
ER 図は [08_database.md](08_database.md#全体図) にあります（ファイル間の参照関係を同じ形式で表しています）。

## シーケンス図
### UC-001 ／ UC-002：探して参照する
```mermaid
sequenceDiagram
  actor A as AI エージェント
  participant M as iconkit MCP
  participant C as catalog.jsonl
  participant F as icons/ SVG
  A->>M: search_icons("検索 ボタン")
  M->>M: 語で分割し一致点を計算
  M-->>A: icons[20]（SVG なし）+ hint
  A->>M: get_icon("tabler.search", "react")
  M->>C: ID を引く
  C-->>M: メタデータ
  M-->>A: import 文・usage・説明
  A->>A: import 文をコードに書く
```
見てほしいところ：`search_icons` では SVG ファイルを読みません。SVG は形式 `svg` のときだけ読みます。

### UC-002 の例外：ID が見つからない
```mermaid
sequenceDiagram
  actor A as AI エージェント
  participant M as iconkit MCP
  A->>M: get_icon("tabler.serch")
  M-->>A: isError NOT_FOUND suggestions=[tabler.search]
  A->>M: get_icon("tabler.search")
  M-->>A: 成功
```

### UC-003 ／ UC-004：選んでビルドする
```mermaid
sequenceDiagram
  actor U as 管理者
  participant CLI as iconkit CLI
  participant G as SCR-001 ギャラリー
  participant Cur as curated/
  participant D as dist/
  U->>CLI: import
  CLI->>CLI: セットを取得・展開
  U->>CLI: gallery
  CLI->>D: gallery/index.html
  U->>G: 開いてチェック
  G->>G: localStorage に保存
  U->>G: エクスポート
  G->>Cur: selection.json
  U->>Cur: descriptions.json を編集
  U->>CLI: build
  CLI->>D: catalog.jsonl・icons/・SKILL.md
  CLI-->>U: 未確認の ID 一覧
```
見てほしいところ：ギャラリーと CLI はファイル（`selection.json`）でのみつながります。ギャラリーはサーバーを持ちません（BR-03）。

### UC-004 の例外：選択名が候補に無い
```mermaid
sequenceDiagram
  actor U as 管理者
  participant CLI as iconkit CLI
  U->>CLI: build
  CLI->>CLI: 選択名を候補から探す
  CLI-->>U: 異常終了: 未解決の名前と取り込み版
  U->>CLI: gallery（確認して選択し直す）
```

## 状態遷移図
収録におけるアイコンの状態。状態は明示的なカラムとしては持たず、`selection.json` と `descriptions.json` の有無から決まる。
```mermaid
stateDiagram-v2
  [*] --> 候補: import
  候補 --> 収録: selection.json に含まれる
  収録 --> 候補: selection.json から外れる
  収録 --> 説明未確認: build（descriptions.json に無い）
  説明未確認 --> 収録: 説明を確定
  収録 --> [*]
```
見てほしいところ：「説明未確認」はビルド時にたたき台が作られ、管理者が確定させると「収録」に戻ります。どちらの状態でも AI は検索できます（たたき台の説明で機能するため）。
