# 認証・認可サーバの外部契約

開発例では発行者を `http://127.0.0.1:9000`、タスクAPIの宛先を `http://localhost:8080` とする。これらは環境別の識別子であり、末尾のスラッシュを含めて完全一致で照合する。本番の公開URIとコールバックはHTTPSを使用する。[機能仕様](../spec.md)・[判断根拠](../research.md)

## ブラウザとログインセッション

| メソッドとパス | 入力 | 結果 |
|---|---|---|
| `GET /registrations` | なし | 認証サーバがメールアドレス・パスワードの登録フォームを返す。 |
| `POST /registrations` | フォーム `email`、`password`、CSRFトークン | 成功するとログイン画面へリダイレクトする。登録しただけではログインしない。形式・長さ・重複が不正ならフォームにエラーを表示しアカウントを追加しない。 |
| `GET /sessions` | ブラウザのCookie | 未ログインならログインフォーム、有効なログイン中ならログアウト操作を表示する。 |
| `POST /sessions` | フォーム `email`、`password`、CSRFトークン | 認証成功時にセッションIDを更新し、`Set-Cookie: SESSION=…` を返す。認可要求の途中なら保存した要求へ復帰する。失敗時にはログイン状態を付与しない。 |
| `DELETE /sessions/current` | セッションCookieとCSRFトークン | 共有セッションを削除し、Cookieを失効させ、ログイン画面に戻る。ブラウザ画面には、CSRF付きのフォームPOSTを `_method=DELETE` として送るボタンを設ける。サーバではHTTPメソッド変換をSecurityより先に行う。 |

セッションCookieは発行者ホストに限定し `Path=/`、`HttpOnly`、`SameSite=Lax`、HTTPS環境では `Secure` を付ける。ローカルHTTPの例のみ `Secure` を無効にする。フォームのCSRF保護でログイン前にCookieが作られる場合も、本人確認が成立するのはログイン成功時である。タスクAPIはCookieを本人確認に使わない。

## クライアントと公開メタデータ

| 登録 | クライアントID | 開発時のコールバック | 接続先 |
|---|---|---|---|
| React | `react-spa` | `http://localhost:3000/auth/callback` | タスクAPI。実際のフロントエンド接続は後続課題で扱う。 |
| Postman | `postman-dev` | `https://oauth.pstmn.io/v1/browser-callback` | タスクAPI。開発検証時に限り追加の宛先を設定できる。本番はこの登録全体を読み込まない。 |

両方とも公開クライアントで `token_endpoint_auth_method=none`、`authorization_code`、PKCE `S256`、スコープ `openid` を使う。登録済みコールバックは文字列で照合する。`GET /.well-known/openid-configuration` で `issuer`、`authorization_endpoint`、`token_endpoint`、`jwks_uri` を公開する。以下のエンドポイントをSpringの `AuthorizationServerSettings` に登録し、`GET /oauth2/jwks` は公開鍵を返す。

### 1. ブラウザから認可を要求する

`GET /oauth2/authorizations` のクエリに `response_type=code`、`client_id`、`redirect_uri`、`scope=openid`、`code_challenge_method=S256`、`code_challenge`、`resource` を指定する。クライアントは要求にひも付く `state` を生成し、コールバックで照合する。開発検証では `nonce` も生成し、IDトークンで照合する。

`resource` は登録済みの許可宛先を1件だけ受け付ける。同じ値の重複を含む複数指定、省略、許可外は `invalid_target`。ログインが必要ならブラウザをログイン画面へ誘導する。有効なセッションがあれば本人確認を引き継ぎ、事前に許可された宛先では初回から同意画面を省略する。成功時は登録済みコールバックに `code` と、指定された `state` を返す。

`client_id` と `redirect_uri` の組を検証できない場合は認証サーバ上でエラーを表示する。検証済みコールバックがある認可要求エラーだけをそこへ戻し、元の `state` があれば返す。

### 2. コードをトークンに交換する

`POST /oauth2/tokens` に `Content-Type: application/x-www-form-urlencoded` で以下を送る。公開クライアントはブラウザのセッションCookieやクライアントシークレットを送る必要はない。

| パラメータ | 値 |
|---|---|
| `grant_type` | `authorization_code` |
| `client_id`、`redirect_uri` | 認可時と同一のクライアントとコールバック |
| `code`、`code_verifier` | 交付された未使用コードと、その要求のPKCE verifier |
| `resource` | 認可時と同一の許可宛先を明示して1件 |

成功は `200`、JSONの `access_token`、`token_type=Bearer`、`expires_in=300`（発行時）、`id_token` を返す。公開クライアントへの `refresh_token` 発行は0件。`Cache-Control: no-store` を付ける。コード交換時にも宛先の個数・許可・認可時との一致を確認し、違反は `400` と `{"error":"invalid_target"}`。期限切れ・使用済みコード、PKCE不一致、元ログインセッションの終了は `400` と `{"error":"invalid_grant"}`。失敗時はトークンを返さない。新しいセッションで取得するときには、認可要求からやり直す。

| 値 | クライアントでの使い方 | 検証 |
|---|---|---|
| IDトークン | ログイン結果を確認し `sub` を本人の識別子として取得する | 信頼するissuerの公開鍵で署名、`iss`、自分の `client_id` 宛ての `aud`、期限、要求に結び付けた `nonce`（送信時）等をOIDCに従って照合する。 |
| アクセストークン | 対象APIへのHTTP要求で `Authorization: Bearer <access_token>` を1本だけ付ける | 対象APIが `typ=at+jwt`、許可した署名方式と公開鍵、`iss`、自分だけを指す `aud`、`now < exp`、UUIDの `sub` を検証する。 |

2つのAPIを利用するときは、それぞれの `resource` で手順1・2を実施する。有効なログインセッションを使い回し、APIリクエストごとに送り先と一致するアクセストークンを選ぶ。ログアウト後に新しくコードを交換するには再ログインが必要で、発行済みのアクセストークンの期限は発行から5分である。
