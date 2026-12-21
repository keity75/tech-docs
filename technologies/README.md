# 技術解説

プロトコル・ミドルウェア・基盤技術など「それは何で、どう動くのか」をまとめるドキュメント群。
テンプレート: [tech-explainer-template.md](../_templates/tech-explainer-template.md)

## カテゴリ
### network（ネットワーク）
- [HTTPS](network/https.md)
- [SSH](network/ssh.md)

### auth（認証・認可）
推奨の読み順: セッション → Bearer → JWT → OAuth 2.0 → OIDC → 各トークン → Auth0
- [セッション](auth/session.md)
- [Bearer トークン](auth/bearer-token.md)
- [JWT](auth/jwt.md)
- [OAuth 2.0](auth/oauth2.md)
- [OpenID Connect (OIDC)](auth/oidc.md)
- [ID トークン](auth/id-token.md)
- [アクセストークン](auth/access-token.md)
- [リフレッシュトークン](auth/refresh-token.md)
- [Auth0](auth/auth0.md)

### web（ブラウザ・Web の仕組み）
- [オリジンと同一オリジンポリシー](web/origin.md)
- [CORS](web/cors.md)

### container（コンテナ）
- [Docker](container/docker.md)

## 追加するとき
- 既存カテゴリに置く、または新規カテゴリのディレクトリを作る（例: `database/`, `security/`, `os/`, `web/`）
- 本ファイルとルート README の目次に追記する
