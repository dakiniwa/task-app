# 雛形から受け入れまでの確認手順

SCRUM-35では最初の単独ビルド・起動までを実施する。以降は対応チケットの実装後に順次実施し、SCRUM-41で全体を通す。コマンドはリポジトリルートからBashで実行する。必要なものはJDK 25、Docker、Postman Desktop、ブラウザ、curl、jq。IDトークンをローカルで検証する例ではPython 3も使う。[実装順序](plan.md)・[プロトコル契約](contracts/authentication.md)

## 1. SCRUM-35で自分で雛形を作る

1. `feature/SCRUM-34` から `feature/sub/SCRUM-35` を作る。Mavenの独立したJARプロジェクトを `auth-server/` に配置し、groupを `com.example`、artifactを `auth-server`、パッケージを `com.example.authserver` にする。
2. `backend/pom.xml` と同じSpring Boot親バージョン `4.0.6`、Java `25` を選び、`backend/.mvn/wrapper/`、`mvnw`、`mvnw.cmd` のWrapper一式を同じ構成で置く。まずWeb MVC、起動クラス、起動テストを含む最小構成で下の最初の2コマンドを順に実行する。
3. 起動ログで指定したポートを確認して停止する。その後に認可サーバとDB接続を追加する。DB導入後は手順2・3の環境で同じ単独起動を確認する。タスクAPIを単独起動するときは認証アプリを停止して確認する。

```bash
(cd auth-server && ./mvnw clean verify)
(cd auth-server && SERVER_PORT=9000 ./mvnw spring-boot:run)
```

## 2. 独立した検証用DBと署名鍵を用意する

以下は新規の使い捨てDBで1回実行する例。既存DBを使う場合は、同じ権限を持つ別ロールと接続先を用意する。認証ロールに `auth`、タスクロールに `public` のテーブル作成権限を与える。例のパスワードはこのローカル環境専用である。

```bash
docker run -d --name scrum34-pg -p 127.0.0.1:55434:5432 \
  -e POSTGRES_PASSWORD=local-db-only -e POSTGRES_DB=taskapp postgres:18
until docker exec scrum34-pg pg_isready -h 127.0.0.1 -U postgres -d taskapp >/dev/null 2>&1; do sleep 1; done
docker exec -i scrum34-pg psql -U postgres -d taskapp -v ON_ERROR_STOP=1 <<'SQL'
CREATE ROLE auth_app LOGIN PASSWORD 'local-auth-only';
CREATE ROLE task_app LOGIN PASSWORD 'local-task-only';
CREATE SCHEMA auth AUTHORIZATION auth_app;
GRANT USAGE, CREATE ON SCHEMA public TO task_app;
SQL

export AUTH_KEYSTORE_PATH="${TMPDIR:-/tmp}/scrum34-$UID/signing.p12"
mkdir -p -m 700 "$(dirname "$AUTH_KEYSTORE_PATH")"
export AUTH_KEYSTORE_PASSWORD=local-key-only
keytool -genkeypair -alias auth-signing -keyalg RSA -keysize 3072 \
  -sigalg SHA256withRSA -dname 'CN=SCRUM-34 local' -validity 365 \
  -storetype PKCS12 -keystore "$AUTH_KEYSTORE_PATH" -storepass:env AUTH_KEYSTORE_PASSWORD
```

## 3. ビルドし、別々の端末で起動する

```bash
(cd auth-server && ./mvnw clean verify)
(cd backend && ./mvnw clean verify)
```

認証アプリ用端末で次を実行する。`AUTH_ISSUER` は全号機に共通のブラウザから見える発行者、`AUTH_POSTMAN_RESOURCES` はローカルの `postman-dev` に許可する宛先のカンマ区切りリスト。PKCS12の `auth-signing` エントリと固定の鍵IDを全号機で使う。

```bash
export AUTH_ISSUER=http://127.0.0.1:9000
export AUTH_KEYSTORE_PATH="${TMPDIR:-/tmp}/scrum34-$UID/signing.p12"
export AUTH_KEYSTORE_PASSWORD=local-key-only
export AUTH_POSTMAN_RESOURCES=http://localhost:8080
export SPRING_PROFILES_ACTIVE=local SERVER_PORT=9000
export SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:55434/taskapp?currentSchema=auth'
export SPRING_DATASOURCE_USERNAME=auth_app SPRING_DATASOURCE_PASSWORD=local-auth-only
(cd auth-server && ./mvnw spring-boot:run)
```

タスクAPI用端末で次を実行する。JWTのissuerとJWKS URIを併記し、起動時のディスカバリへの依存を避ける。両方を起動したら、別端末からメタデータに設定どおりのURLが出ることを確認する。

```bash
export SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://127.0.0.1:9000
export SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI=http://127.0.0.1:9000/oauth2/jwks
export TASK_AUDIENCE=http://localhost:8080 SERVER_PORT=8080
export SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:55434/taskapp?currentSchema=public'
export SPRING_DATASOURCE_USERNAME=task_app SPRING_DATASOURCE_PASSWORD=local-task-only
(cd backend && ./mvnw spring-boot:run)
```

```bash
curl -fsS http://127.0.0.1:9000/.well-known/openid-configuration |
  jq '{issuer,authorization_endpoint,token_endpoint,jwks_uri}'
```

## 4. 利用者を登録し、Postmanで本人と宛先を確認する

1. ブラウザで `http://127.0.0.1:9000/registrations` を開く。12文字の `abcdefghijkl` と検証用メールアドレスで登録し、ログイン画面に戻ることを確認する。登録直後に認可要求するとログインが必要になる。別アドレス＋11文字、不正なアドレス、大小文字だけ変えた登録はすべて失敗する。大小文字を変えて正しいパスワードでログインすると同一の本人として利用できる。
2. Postman Desktopで **OAuth 2.0 → Authorization Code (With PKCE)**、**Authorize using browser** を選ぶ。下表の値を入れる。発行要求ごとに新しい `state` と `nonce` を生成する（例 `openssl rand -hex 16` をそれぞれ1回）。PostmanのPKCE verifierも要求ごとに新しい値を使う。
3. **Get New Access Token** を実行する。コールバックで `state` が要求と一致すること、初回から同意画面が出ないこと、結果にIDトークンとアクセストークンがありリフレッシュトークンがないことを確認する。

| Postmanの項目 | 開発設定 |
|---|---|
| Callback URL | `https://oauth.pstmn.io/v1/browser-callback` |
| Auth URL / Access Token URL | `http://127.0.0.1:9000/oauth2/authorizations` / `http://127.0.0.1:9000/oauth2/tokens` |
| Client ID / Client Secret | `postman-dev` / 空欄。クライアントIDを本文に含め、Basic認証を付けない。 |
| Code Challenge Method / Scope | `SHA-256`（S256）/ `openid` |
| State | 生成した `state` |
| Advanced Options → Auth Request | `resource=http://localhost:8080` と、生成した `nonce` |
| Advanced Options → Token Request | `resource=http://localhost:8080`（本文） |

ブラウザでの認可とPKCEの設定はPostmanの説明を参照する。[Postman OAuth 2.0](https://learning.postman.com/docs/use/send-requests/authorization/oauth-20/)

Postmanで取得したIDトークンを、信頼済みの公開鍵と要求時の `nonce` で検証してから `USER_ID` を得る。以下はローカルで検証する例で、トークンを外部のデコーダに送信しない。`read` の各行では順に要求時のnonce、IDトークン、タスクAPI用アクセストークンを入力する。

```bash
VERIFY_ENV="${TMPDIR:-/tmp}/scrum34-$UID/oidc-check"
python3 -m venv "$VERIFY_ENV"
"$VERIFY_ENV/bin/python" -m pip install 'PyJWT[crypto]>=2.10,<3'
read -r -p 'Nonce: ' NONCE
read -rs -p 'ID token: ' ID_TOKEN && echo
read -rs -p 'Access token: ' ACCESS_TOKEN && echo
export NONCE ID_TOKEN
USER_ID=$("$VERIFY_ENV/bin/python" - <<'PY'
import os, uuid, jwt
issuer = "http://127.0.0.1:9000"
token = os.environ["ID_TOKEN"]
key = jwt.PyJWKClient(issuer + "/oauth2/jwks").get_signing_key_from_jwt(token)
claims = jwt.decode(token, key.key, algorithms=["RS256"], issuer=issuer,
                    audience="postman-dev", options={"require": ["iss", "aud", "sub", "iat", "exp", "nonce"],
                                                     "strict_aud": False})
aud = claims["aud"]
if aud not in ("postman-dev", ["postman-dev"]) or claims["nonce"] != os.environ["NONCE"]:
    raise ValueError("audience or nonce mismatch")
if claims.get("azp", "postman-dev") != "postman-dev":
    raise ValueError("authorized party mismatch")
print(str(uuid.UUID(claims["sub"])))
PY
)
test -n "$USER_ID"
```

## 5. タスク5操作と拒否を確認する

発行から5分以内に実行する。期限を過ぎた場合は有効なログインセッションで手順4の認可要求を再実行し、新しいアクセストークンを使用する。Postmanで実行するときも、付けるヘッダはタスクAPI用の `Authorization: Bearer …` のみでよい。[タスクAPI契約](contracts/task-api.yaml)

```bash
API="http://localhost:8080/users/$USER_ID/tasks"
AUTH_HEADER="Authorization: Bearer $ACCESS_TOKEN"
curl -fsS -H "$AUTH_HEADER" "$API"
TASK_ID=$(curl -fsS -H "$AUTH_HEADER" -H 'Content-Type: application/json' \
  -d '{"title":"受け入れ確認","status":"TODO"}' "$API" | jq -er '.id')
curl -fsS -H "$AUTH_HEADER" "$API/$TASK_ID"
curl -fsS -X PUT -H "$AUTH_HEADER" -H 'Content-Type: application/json' \
  -d '{"title":"更新済み","status":"DOING"}' "$API/$TASK_ID"
curl -sS -o /dev/null -w '%{http_code}\n' -X DELETE -H "$AUTH_HEADER" "$API/$TASK_ID"
curl -sS -w '\n%{http_code}\n' -H "$AUTH_HEADER" "$API/$TASK_ID"
```

新規本人なら一覧は `[]`。登録201、詳細と更新200、削除204、削除後の詳細は共通形式の404を期待する。別のブラウザプロファイルで利用者Bを登録し、Bの一件を残してから以下を比較する。

| 条件 | 期待結果 |
|---|---|
| AとBそれぞれのトークン・本人URLで5操作 | 各人が本人の未削除タスクだけを取得・更新できる。 |
| Aの有効なトークンでBのURLを指定 | 登録・一覧・詳細・更新・論理削除すべて404。Bのトークンで一覧と詳細を再取得し、件数・内容が同一。 |
| AのURLにBのID、存在しないID、削除済みIDをそれぞれ指定 | 詳細・更新・削除すべて同じ404本文。 |
| トークンなしでBのURL、IDトークンをBearerに指定、別宛先のトークン | いずれも `401`、整数の `code` と `message`、`WWW-Authenticate: Bearer`。 |
| Aの認証サーバ画面でログアウト | 元のアクセストークンは期限内なら本人一覧200。新しい認可要求はログイン画面へ移る。 |

## 6. 宛先追加・時間境界・複数号機を再現する

- **追加宛先**　認証アプリの端末で `AUTH_POSTMAN_RESOURCES=http://localhost:8080,http://localhost:8082` に変更して再起動する。タスクAPIと同じDB・issuer・JWKS設定を用意した別端末で `(cd backend && SERVER_PORT=8082 TASK_AUDIENCE=http://localhost:8082 ./mvnw spring-boot:run)` を実行する。この2つ目のプロセスは検証専用。Aの同じブラウザで `resource` を8080・8082に分け、2回取得する。それぞれの `/users/{userId}/tasks` に両トークンを送り、自分宛ては200、他方宛ては401を確認する。許可設定追加による既存APIのコード変更は0件。
- **拒否される要求**　開発用クライアントで `resource` の省略、パラメータを2本送る場合、許可外の場合をそれぞれ試す。交換側では毎回新しいコードを取り、認可側で許可した宛先を別の許可済み宛先に変える場合も試す。全ケースで発行0件。コード再利用・PKCE不一致・発行元セッション終了後の交換は `invalid_grant`。
- **複数号機**　下の認証側統合テストでは、同じ公開issuer・Cookie・署名鍵・PostgreSQLを使うアプリを2台起動し、テスト側で同じホストへの要求の転送先を固定する。1号機でログイン、2号機で最初の認可、1号機で交換して再入力0回。別シナリオで同一コードを両号機へ同時に送り成功1回。1号機でログアウトを完了した直後、古いCookieを2号機に送ると再ログインになる。
- **時間境界**　認証側では共有DBの最終利用・失効時刻を制御し、29分59秒と30分を独立したケースで比較する。途中にタスク一覧を呼び、セッション期限が延びないことも確認する。API側では実際に署名されたJWTと検証用Clockを使い、発行時刻＋299秒は200、＋300秒は401。署名・issuer・宛先数・期限必須・IDトークンも独立に検証する。
- **本番構成**　本番プロファイルを使った設定テストでReactだけが登録され、`postman-dev` とPostmanコールバックの登録が0件であることを確かめる。

上記で時刻や号機を再現するテストはSCRUM-37〜39の実装で追加する。テストクラス名と個別実行コマンドを以下に定める。

```bash
(cd auth-server && ./mvnw -Dtest=SharedLoginSessionIntegrationTest,AuthorizationCodeExchangeIntegrationTest test)
(cd backend && ./mvnw -Dtest=AccessTokenValidationIntegrationTest test)
```

## 7. DBの分離を確認する

上で登録・タスク操作を行った検証DBで、アカウントが `auth.accounts`、タスクが `public.tasks` に保存され、タスク実行ロールのままで本人の登録・一覧を実行できたことを確認する。次の権限照会は `f`、スキーマをまたぐ外部キーは `0` が期待値。DBを停止せず、アプリを一方ずつ停止して他方を新規起動できれば、独立起動の確認も完了する。

```bash
docker exec -i scrum34-pg psql -U postgres -d taskapp <<'SQL'
SELECT count(*) FROM auth.accounts;
SELECT count(*) FROM public.tasks;
SELECT has_schema_privilege('task_app', 'auth', 'USAGE');
SELECT count(*) FROM pg_constraint c
JOIN pg_class src ON src.oid = c.conrelid
JOIN pg_class dst ON dst.oid = c.confrelid
WHERE c.contype = 'f' AND src.relnamespace <> dst.relnamespace
  AND 'auth'::regnamespace IN (src.relnamespace, dst.relnamespace);
SQL
```
