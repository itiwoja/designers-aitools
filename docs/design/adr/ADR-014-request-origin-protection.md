# ADR-014：無認証ローカルモードでも Host / Origin 検証で外部 Web ページからの書き込みを防ぐ
- 状態：承認 ／ 日付：2026-12-14 ／ 決定者：Claude判断（定石）
- 影響する ID：REQ-010, FR-001, FR-009, NFR-005, API-001〜012, D-49

## 状況
v0.3 は「`127.0.0.1` 待ち受けなら認証不要」としていた。しかしオーナーのブラウザで開いた**任意の外部 Web ページ**は、`127.0.0.1:3840` へリクエストを送れる。
- **CSRF**：`fetch('http://127.0.0.1:3840/api/icons', { method: 'POST', body: … , mode: 'no-cors' })` のような単純リクエストは CORS プリフライトなしで届く。
- **DNS リバインディング**：攻撃者ドメインを `127.0.0.1` に解決させ、同一オリジン扱いで `/mcp` や `/api/*` を読み書きする。MCP 仕様も Streamable HTTP サーバーに `Origin` 検証を求めている。
- **ローカルリバースプロキシ**：`tailscale serve` や Caddy を同一ホストで動かすと、iconkit から見た接続元は `127.0.0.1` のままなので、無認証モードがそのまま外部へ公開される。

## 決定
すべての `/mcp`・`/api/*` リクエストに次を適用する（`AuthMiddleware` の前段 `RequestGuard`）。
1. **Host 検証**：`ICONKIT_TOKEN` 未設定時は `Host` ヘッダーが `127.0.0.1:<PORT>` / `localhost:<PORT>` / `[::1]:<PORT>` 以外なら `403 FORBIDDEN`。`Forwarded` / `X-Forwarded-For` / `X-Forwarded-Host` が付いていても `403`（プロキシ経由とみなす）。
2. **Origin 検証**：`Origin` ヘッダーがある場合、自サーバーのオリジン（`http(s)://<Host>`）と一致しなければ `403 FORBIDDEN`。ヘッダーなし（CLI・エージェント）は許可。
3. **Content-Type 強制**：`POST` / `PATCH` / `DELETE` は `Content-Type: application/json` 以外を `415` で拒否し、単純リクエスト化を防ぐ。CORS ヘッダーは一切返さない。

## 代替案
| 案 | 良い点 | 悪い点 | 不採用の理由 |
|---|---|---|---|
| ローカルでも常にトークン必須 | 最も単純で強い | ローカル開発の「URL だけで繋がる」手軽さ（US-006）を失う | 検証 3 点で同等の防御ができる |
| CSRF トークン（Double Submit） | Web UI の定石 | MCP クライアントには使えず、DNS リバインディングは防げない | Host 検証の方が対象範囲が広い |

## 影響
- エラーコードに `FORBIDDEN`（403）と `UNSUPPORTED_MEDIA_TYPE`（415）が加わる。
- リバースプロキシ経由で公開する場合は **必ず `ICONKIT_TOKEN` を設定**する運用になる（無認証のまま公開すると全リクエストが 403 になり、誤公開が「動かない」形で表面化する）。
