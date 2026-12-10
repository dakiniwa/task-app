# 実装タスク　認証・認可サーバとリソースサーバへのアクセス制御

親ブランチ `feature/SCRUM-34` で管理する。各チケットは直前の変更を取り込んだ親から `feature/sub/SCRUM-x` を作り、その範囲のタスクを実施して親へPRする。全サブタスク完了後に親から `main` へPRする。

| Jira | タスク範囲 | このチケットで確認できること |
|---|---|---|
| SCRUM-35 | T001〜T008 | 手作業で作った雛形の単独起動、認証用DB基盤 |
| SCRUM-36 | T009〜T015 | 登録成功・入力不正・重複、登録直後は未ログイン |
| SCRUM-37 | T016〜T021 | ログイン、2号機での引き継ぎ、30分の期限、ログアウト |
| SCRUM-38 | T022〜T031 | OIDC・PKCEによるクライアントとAPI宛先別のトークン発行 |
| SCRUM-39 | T032〜T038 | タスクAPIのJWT検証と共通形式の401 |
| SCRUM-40 | T039〜T043 | タスク5操作の本人照合と共通形式の404 |
| SCRUM-41 | T044〜T048 | Postmanからの一連の操作、時間境界、接続先追加、DB分離 |

対象パスはリポジトリルート基準。`[P]` は下の並列実行例で同時に着手できるタスク、`[US1]`〜`[US4]` は仕様のユーザーストーリーを表す。テスト項目は、先に対象の振る舞いをテストに記述し、実装後に同じテストの成功を確認する。[機能仕様](spec.md)・[実装計画](plan.md)・[技術調査](research.md)・[データモデル](data-model.md)・[認証契約](contracts/authentication.md)・[タスクAPI契約](contracts/task-api.yaml)・[検証手順](quickstart.md)

## Phase 1　セットアップ（SCRUM-35）

**目標**　自分で最小のSpring Bootアプリを作り、DB・認証を組み込む前にビルドと起動を体験する。雛形作成時は[検証手順の手順1](quickstart.md)を使う。

- [ ] T001 `auth-server/pom.xml` を作成し、`backend/pom.xml` に合わせたBoot 4.0.6・Java 25の独立Maven JARにWeb MVCと起動テストに必要な依存を設定する。groupは `com.example`、artifactは `auth-server` とする。
- [ ] T002 [P] `backend/mvnw`、`backend/mvnw.cmd`、`backend/.mvn/wrapper/maven-wrapper.properties` をそれぞれ `auth-server/mvnw`、`auth-server/mvnw.cmd`、`auth-server/.mvn/wrapper/maven-wrapper.properties` に配置し、Unix版の実行権限を確認する。
- [ ] T003 [P] `auth-server/src/main/java/com/example/authserver/AuthServerApplication.java` に起動クラスを、`auth-server/src/test/java/com/example/authserver/AuthServerApplicationTests.java` にSpringコンテキストの起動テストを作る。
- [ ] T004 `auth-server/mvnw` で `clean verify` と `SERVER_PORT=9000 ./mvnw spring-boot:run` を同ディレクトリから順に実行する。`backend/` を停止した状態でテスト成功と9000番での起動を確認し、停止する。

**練習の区切り**　T004までで雛形が単独起動する。SCRUM-35の残りは次のDB基盤である。

## Phase 2　共通基盤（SCRUM-35）

**目標**　共用PostgreSQLが稼働していれば、両アプリを個別にビルド・起動できる。NFR-001・NFR-002の前提をここで確立する。

- [ ] T005 `auth-server/pom.xml` にBoot管理の認可サーバ、フォーム描画・入力検証、Data JPA、PostgreSQL JDBC、FlywayのPostgreSQL対応、Security Test・Testcontainers PostgreSQLの依存を追加する。
- [ ] T006 `auth-server/src/main/resources/application.yaml` に認証アプリの独立ポート、DB接続、Flywayの対象 `auth` スキーマ、Hibernateの `validate` を設定する。`specs/002-authentication-authorization/quickstart.md` 手順2の専用ロールを使い、タスク側から認証テーブルを参照できない構成にする。
- [ ] T007 `auth-server/src/test/java/com/example/authserver/AuthServerApplicationTests.java` と `auth-server/src/test/java/com/example/authserver/PostgresTestConfiguration.java` で、TestcontainersのPostgreSQL 18を使って認証アプリの起動とFlywayの接続先を検証する。手元の開発DBが停止していても `clean verify` が通るようにする。
- [ ] T008 `specs/002-authentication-authorization/quickstart.md` 手順2・3に沿って `auth-server/mvnw` と `backend/mvnw` で個別ビルドし、共用DBだけを起動した状態から一方ずつ単独起動する。認証側のマイグレーション履歴が `auth` にあることを確認する。

## Phase 3　US1 登録したアカウントでログインし、利用を終える（P1）

**目標**　登録・ログイン・ログアウトを認証サーバ内で完結させる。**独立検証**　フォームと実際の共有DBを使う。登録直後の未ログイン、大小文字を変えたログイン、同じCookieでの号機切り替え、無操作30分とログアウト直後の失効を確認する。

### SCRUM-36　利用者登録（FR-001・FR-002・FR-003・FR-004、SC-001）

- [ ] T009 [P] [US1] `auth-server/src/test/java/com/example/authserver/account/AccountRegistrationIntegrationTest.java` にフォームの契約テストを作る。空白を含む12文字で成功してログイン画面へ戻ること、直後は未ログインであること、11文字・不正形式メール・大小文字だけ異なる再登録でアカウントが増えないことを確認する。
- [ ] T010 [P] [US1] `auth-server/src/test/java/com/example/authserver/account/AccountEmailUniquenessIntegrationTest.java` で、同一メールの表記を変えた2件を同時に登録し、PostgreSQLに1件だけ残り、もう一方に通常の登録エラーが返ることを検証する。
- [ ] T011 [P] [US1] `auth-server/src/main/resources/db/migration/V1__create_accounts.sql` と `auth-server/src/main/java/com/example/authserver/account/domain/Account.java` にアカウントの定義を対応付け、登録時のUUID採番とDBの一意制約を実装する。[アカウント.id、アカウント.email_normalized、アカウント.password_hash](data-model.md)
- [ ] T012 [P] [US1] `auth-server/src/main/java/com/example/authserver/account/dto/RegistrationRequest.java` でメールとパスワードを検証し、空白・末尾を保持したUnicodeコードポイントの文字数で判定する。[登録フォームのメール形式・パスワード入力](data-model.md#入力と永続化の不変条件)
- [ ] T013 [US1] `auth-server/src/main/java/com/example/authserver/account/repository/AccountRepository.java`、`auth-server/src/main/java/com/example/authserver/account/service/RegistrationService.java` と `auth-server/src/main/java/com/example/authserver/config/PasswordConfig.java` にメール正規化・検索、ソルト付きPBKDF2による保存、競合時のエラー変換を実装する。ログインからも同じ正規化を利用できるようにする。[アカウント.email_normalized、アカウント.password_hash](data-model.md)・[パスワード保存の設定](research.md)
- [ ] T014 [US1] `auth-server/src/main/java/com/example/authserver/account/controller/RegistrationController.java`、`auth-server/src/main/resources/templates/registrations.html`、`auth-server/src/main/java/com/example/authserver/config/FormSecurityConfig.java` で `GET/POST /registrations` を公開する。CSRFを検証し、Serviceの成功時は `/sessions` へ遷移、入力不正・競合時はフォームにエラーを表示する。
- [ ] T015 [US1] `auth-server/src/main/java/com/example/authserver/account/controller/SessionPageController.java` と `auth-server/src/main/resources/templates/sessions.html` で遷移先の `GET /sessions` を提供する。T009・T010を実行し、登録だけでは認証されず、ブラウザからログインフォームを開けることを確認する。

### SCRUM-37　ログイン・セッション・ログアウト（FR-002・FR-004・FR-005・FR-006、SC-003）

- [ ] T016 [P] [US1] `auth-server/src/test/java/com/example/authserver/session/SharedLoginSessionIntegrationTest.java` に、同じ公開ホスト・同じDBを使う2つのアプリインスタンスへ交互に送るテストを作る。Cookieの引き継ぎ、29分59秒と30分ちょうどの別ケース、別号機ログアウト後の旧Cookieを検証する。
- [ ] T017 [P] [US1] `auth-server/src/test/java/com/example/authserver/account/FormLoginIntegrationTest.java` に、メール表記を変えた正しいログイン、誤パスワード、ログイン成功時のセッションID更新、CSRF付きログアウトのフォーム契約を記述する。
- [ ] T018 [P] [US1] `auth-server/pom.xml`、`auth-server/src/main/resources/db/migration/V2__create_spring_session.sql`、`auth-server/src/main/resources/application.yaml` にSpring Session JDBCのPostgreSQL用テーブルと期限を設定する。DDLはFlywayに一本化し、全号機のCookie名・ホスト範囲・属性を認証契約に合わせる。[ログインセッション.内部主キー、ログインセッション.公開セッションID、ログインセッション.作成時刻、ログインセッション.最終利用時刻、ログインセッション.失効時刻、ログインセッション.最大無操作時間、ログインセッション.属性](data-model.md)
- [ ] T019 [P] [US1] `auth-server/src/main/java/com/example/authserver/account/service/AccountUserDetailsService.java` で既存の正規化メール検索とパスワード照合をログインに接続する。共有可能なprincipalにUUIDを設定し、認証後のセッションにパスワードを保存しない。[ログインセッション.principal、アカウント.id、アカウント.email_normalized、アカウント.password_hash](data-model.md)
- [ ] T020 [US1] `auth-server/src/main/java/com/example/authserver/config/FormSecurityConfig.java` と `auth-server/src/main/resources/templates/sessions.html` に `POST /sessions`、認証済み画面、`DELETE /sessions/current` を接続する。認証時のセッションID更新、保存要求への復帰、CSRF付きメソッド変換の順序、全号機でのセッション削除とCookie失効を実装する。
- [ ] T021 [US1] `auth-server/mvnw` からT009・T010・T016・T017を実行する。両号機で同じ本人を識別でき、期限到達・ログアウト直後に旧Cookieで `GET /sessions` を開くとログインフォームに戻ることを確認する。

## Phase 4　US2 利用を許可されたAPIに接続する（P1・SCRUM-38）

**目標**　公開クライアントが、`openid` スコープで本人を示すIDトークンと要求したAPIだけで使えるアクセストークンを取得できる。**独立検証**　同一利用者・クライアントで許可宛先2件を個別に要求し、両方のJWTを検証する。宛先の省略・複数・許可外では発行0件。タスクAPIの起動は不要。FR-007・FR-008・FR-009・FR-010・FR-011、SC-002・SC-003に対応する。

- [ ] T022 [P] [US2] `auth-server/src/test/java/com/example/authserver/authorization/ResourceAuthorizationIntegrationTest.java` に、事前許可された初回の同意省略、有効なセッションでの再要求、宛先の省略・重複・複数・許可外の拒否、未登録コールバックへの転送防止を含む認可要求テストを作る。
- [ ] T023 [P] [US2] `auth-server/src/test/java/com/example/authserver/authorization/AuthorizationCodeExchangeIntegrationTest.java` に、別号機・Cookieなしでのコード交換、同時交換の成功1件、PKCE不一致・使用済み・期限切れ・元セッション終了時の拒否を記述する。交換時だけ宛先を省略・複数指定・差し替えした場合の `invalid_target` も確認する。
- [ ] T024 [P] [US2] `auth-server/src/test/java/com/example/authserver/authorization/OidcTokenContractIntegrationTest.java` で、メタデータ・JWKSに基づく署名、クライアント宛てIDトークンのnonceと本人、API別のアクセストークンの本人・宛先・期限、リフレッシュトークン発行0件を検証する。本番構成にPostmanのID・コールバックが登録されないケースも加える。
- [ ] T025 [P] [US2] `auth-server/src/main/java/com/example/authserver/config/ClientRegistrationConfig.java`、`auth-server/src/main/resources/application.yaml` と `auth-server/src/main/resources/application-local.yaml` にReact・Postmanと許可宛先の設定を実装する。開発用登録はlocal・開発環境でのみ有効にし、許可宛先の追加を設定だけで行えるようにする。[公開クライアント.client_id、公開クライアント.登録ID、公開クライアント.コールバックURI、公開クライアント.許可スコープ、公開クライアント.PKCE設定、公開クライアント.許可宛先の集合、リソースサーバ.宛先を表す絶対URI](data-model.md)
- [ ] T026 [P] [US2] `auth-server/src/main/java/com/example/authserver/config/SigningKeyConfig.java` に検証手順の外部PKCS12鍵を読み込む設定を追加する。同じ秘密鍵・鍵IDを全号機で利用し、JWKSとして公開するのは公開鍵のみとする。[アクセストークン.alg、アクセストークン.kid](data-model.md)
- [ ] T027 [P] [US2] `auth-server/src/main/resources/db/migration/V3__create_oauth2_authorization.sql` と `auth-server/src/main/java/com/example/authserver/authorization/JdbcAuthorizationConfig.java` にPostgreSQL対応DDLと `JdbcOAuth2AuthorizationService` を設定する。認可要求の属性が別号機で復元可能であることを確認する。[認可要求・認可コード.認可ID、認可要求・認可コード.登録ID、認可要求・認可コード.本人UUID、認可要求・認可コード.登録済みredirect URI、認可要求・認可コード.スコープ、認可要求・認可コード.OIDC nonce](data-model.md)
- [ ] T028 [US2] `auth-server/src/main/java/com/example/authserver/authorization/ResourceAuthorizationRequestValidator.java` で `GET /oauth2/authorizations` のパラメータを単一値化前に検査する。標準のクライアント・redirect URI・scope・PKCE検証を維持し、S256を要求する。認可成功時に確定した宛先と元セッションIDをコードの認可状態に保存する。[認可要求・認可コード.PKCE challenge、認可要求・認可コード.method、認可要求・認可コード.検証済み宛先、認可要求・認可コード.コード発行元のログインセッションID](data-model.md)
- [ ] T029 [US2] `auth-server/src/main/java/com/example/authserver/authorization/AuthorizationCodeExchangeProvider.java` で `POST /oauth2/tokens` の `resource` の個数・許可・保存値との一致を検証する。元セッションの期限を延ばさずに有効性を照合し、同一DBトランザクション内でコード行をロック・再読込して標準のPKCE検証・消費・発行へ渡す。失敗時のOAuthエラーを契約に合わせる。[認可要求・認可コード.コードの期限、認可要求・認可コード.使用状態](data-model.md)
- [ ] T030 [US2] `auth-server/src/main/java/com/example/authserver/authorization/TokenClaimsConfig.java` でコードに束縛した本人と宛先をJWT生成に渡す。IDトークンはOIDC標準生成、アクセス用JWTは専用の種別・単一宛先・発行時刻基準の期限とする。[IDトークン.iss、IDトークン.sub、IDトークン.aud、IDトークン.iat、IDトークン.exp、IDトークン.nonce、アクセストークン.alg、アクセストークン.kid、アクセストークン.typ、アクセストークン.iss、アクセストークン.sub、アクセストークン.aud、アクセストークン.iat、アクセストークン.exp](data-model.md)
- [ ] T031 [US2] `auth-server/src/main/java/com/example/authserver/config/AuthorizationServerConfig.java` でOIDC・メタデータ・公開鍵、認可・交換の標準エンドポイントと拡張を接続し、フォーム用チェーンとの順序を設定する。`specs/002-authentication-authorization/contracts/authentication.md` と照合してT022〜T024を実行し、認可要求 → ログイン → 元の要求に復帰 → 別号機で交換までを通す。

## Phase 5　US3 接続先のAPIが有効な操作権限を確認する（P1・SCRUM-39）

**目標**　タスクAPIでJWT検証をタスク処理より先に行う。**独立検証**　署名したテストJWTと公開鍵、固定Clockで本人の一覧を要求する。発行後299秒は成功、300秒ちょうど・IDトークン・別宛先・認証失敗はすべて共通形式の401。FR-012・FR-013・FR-014、SC-003に対応する。

- [ ] T032 [P] [US3] `backend/src/test/java/com/example/taskapp/common/config/AccessTokenValidationIntegrationTest.java` に、実際に署名したJWT、テスト用JWKSと固定Clockで検証するMockMvcテストを追加する。正常、署名不正、別issuer、複数・別aud、必須期限の欠落、期限の直前・到達、無効なsub、IDトークンを区別する。
- [ ] T033 [P] [US3] `backend/src/test/java/com/example/taskapp/task/controller/TaskBearerErrorIntegrationTest.java` に、トークン未指定・無効なら他人のURLでも5操作の実行前に止まり、共通の401本文と `WWW-Authenticate` が返り、データが変化しないことを確認するテストを作る。
- [ ] T034 [US3] `backend/pom.xml`、`backend/src/main/resources/application.yaml` と `backend/src/test/resources/application-test.yaml` にOAuth2 Resource Server・Security Testの依存と、issuer・直接のJWKS URI・自APIのaudienceを設定する。アプリ起動をissuerのディスカバリから独立させる。[リソースサーバ.信頼するissuer、リソースサーバ.宛先を表す絶対URI](data-model.md)
- [ ] T035 [P] [US3] `backend/src/main/java/com/example/taskapp/common/config/AccessTokenValidationConfig.java` でJWKS・署名方式・型・issuer・宛先・必須の期限とUUIDを検証する。`backend/src/main/java/com/example/taskapp/common/config/TimeConfig.java` のClockを使い `now < exp` を適用し、鍵を検証できない場合も保護操作を拒否する。[アクセストークン.alg、アクセストークン.kid、アクセストークン.typ、アクセストークン.iss、アクセストークン.aud、アクセストークン.exp、アクセストークン.sub](data-model.md)
- [ ] T036 [P] [US3] `backend/src/main/java/com/example/taskapp/common/exception/BearerAuthenticationEntryPoint.java` にBearerチャレンジと既存 `backend/src/main/java/com/example/taskapp/common/exception/ErrorResponse.java` を使った401応答を実装する。トークンや資格情報の値をレスポンス・4xx/5xxログに含めない。
- [ ] T037 [US3] `backend/src/main/java/com/example/taskapp/common/config/ResourceServerSecurityConfig.java` に両タスクパスのセッションレスなBearer認証を設定し、T035・T036を接続する。ブラウザCookieを使わず、POST・PUT・DELETEも有効なBearerだけで利用できることを確認する。
- [ ] T038 [US3] `backend/src/test/java/com/example/taskapp/task/controller/TaskCreateIntegrationTest.java`、`backend/src/test/java/com/example/taskapp/task/controller/TaskReadIntegrationTest.java`、`backend/src/test/java/com/example/taskapp/task/controller/TaskUpdateIntegrationTest.java`、`backend/src/test/java/com/example/taskapp/task/controller/TaskDeleteIntegrationTest.java` の既存要求に本人認証を付け、認証用のUUIDとテストデータを整合させる。`backend/src/test/java/com/example/taskapp/common/exception/GlobalExceptionHandlerTest.java` のMVCスライスでも既存エラーの検証が通るようにし、`backend/mvnw` でT032・T033と既存スイートを実行して、正常・入力不正・未検出・論理削除の回帰を確認する。

## Phase 6　US4 本人のタスクだけを操作する（P1・SCRUM-40）

**目標**　登録済み利用者全員が自分のタスクだけを扱える。**独立検証**　2人分のUUIDと認証済みリクエストで、本人の5操作、他人のURLの5操作、本人URLで他人・存在しない・削除済みIDを指定した各3操作を比較し、拒否時の応答と操作後のデータを検証する。FR-015・FR-016・FR-017・FR-018、SC-004に対応する。

- [ ] T039 [P] [US4] `backend/src/test/java/com/example/taskapp/task/controller/TaskOwnershipIntegrationTest.java` で、BにタスクがあるときもAの初回一覧が空であること、A・Bそれぞれの本人5操作が成功すること、他人のURLの5操作が同じ404になりBのデータが変化しないことを検証する。
- [ ] T040 [P] [US4] `backend/src/test/java/com/example/taskapp/task/controller/TaskItemVisibilityIntegrationTest.java` で、本人のURLに他人・存在しない・削除済みの各IDを指定し、詳細・更新・削除の9通りが同じ404本文となること、対象の状態が変わらないことを検証する。
- [ ] T041 [US4] `backend/src/main/java/com/example/taskapp/task/controller/TaskOwnerInterceptor.java` と `backend/src/main/java/com/example/taskapp/common/config/TaskWebMvcConfig.java` で、JWT認証の後、5操作のルート変数と本人を照合する。所有者不一致はタスク取得や変更より前に既存の `backend/src/main/java/com/example/taskapp/common/exception/TaskNotFoundException.java` に統一する。[タスク.userId、アクセストークン.sub](data-model.md)
- [ ] T042 [US4] `backend/src/main/java/com/example/taskapp/task/service/TaskCreateService.java` と `backend/src/main/java/com/example/taskapp/task/repository/TaskRepository.java` の既存処理を本人照合に接続する。照合済みの所有者で登録・一覧を行い、詳細・更新・削除には既存の所有者＋未削除の検索条件を使用する。既存Entity・DTO・並び順を継承する。[タスク.id、タスク.userId、タスク.title、タスク.description、タスク.status、タスク.deleted、タスク.作成日時、タスク.更新日時](data-model.md)
- [ ] T043 [US4] `backend/mvnw` でT039・T040と回帰スイートを実行する。`specs/002-authentication-authorization/contracts/task-api.yaml` の5操作と照合し、401が所有者照合に先行すること、本人の成功・入力不正・論理削除と他人の404を同じ環境で確認する。

## Phase 7　横断受け入れ（SCRUM-41）

**目標**　2アプリを実際に起動し、利用者2人・宛先2件でSC-001〜SC-005を確認する。以降の結果はSCRUM-41のPRの検証欄に、操作と観測結果を対にして記録する。

- [ ] T044 `specs/002-authentication-authorization/quickstart.md` 手順4でA・Bを登録し、開発用PostmanからPKCEでログインする。署名・issuer・クライアント宛てのaud・nonceを検証したIDトークンのsubでURLを作り、API用アクセストークンで呼び出す。入力不正・重複、初回の同意省略、リフレッシュトークン発行0件、本番構成のPostman登録0件も確認する（SC-001・SC-002）。
- [ ] T045 `specs/002-authentication-authorization/quickstart.md` 手順5と `specs/002-authentication-authorization/contracts/task-api.yaml` を用い、本人の5操作、他人のURL・タスクID、削除済み・存在しないIDをPostmanで比較する。AとBの件数・内容を前後で照合し、未認証401と所有者不一致404を記録する（SC-004）。
- [ ] T046 `specs/002-authentication-authorization/quickstart.md` 手順5・6で、期限後の再取得、ログアウト直後の新規認可と発行済みトークンの自然失効を切り分ける。号機を切り替え、再入力0回、API呼び出しでセッションが延びないこと、最終利用から30分後の再ログインを確認する。5分ちょうど・30分ちょうど・同時交換はT016・T023・T032の境界テストも実行する（SC-003）。
- [ ] T047 `specs/002-authentication-authorization/quickstart.md` 手順6で開発用の追加宛先を設定し、同じ `backend/pom.xml` からビルドしたアプリを別ポート・別audで起動する。同一クライアント・同じ本人で得た2つのトークンを両APIで使い、自分宛てだけが200になることと、宛先の省略・複数・許可外の発行0件を確認する（NFR-003、SC-002・SC-005）。
- [ ] T048 `specs/002-authentication-authorization/quickstart.md` 手順3・7で両アプリを個別に再ビルド・再起動し、登録とタスク操作後に保存先を照合する。タスク用ロールの `auth` 利用権限なし、スキーマ間外部キー0件、認証アプリ停止中のタスクAPI起動を確認し、`specs/002-authentication-authorization/spec.md` の各成功基準に結果を対応付ける（NFR-001・NFR-002）。

## 依存関係と並列実行

チケット完了順は **35 → 36 → 37 → 38 → 39 → 40 → 41**。Phase 1・2が全ストーリーの土台、US1の本人とセッションがUS2の発行に必要になる。US3は署名済みテストJWT、US4は2人分の認証済みリクエストでそれぞれ単独検証できる。実サービスをつないだ検証はSCRUM-41で行う。

| 並列に進められる段階 | 先に終える作業 | 競合しない作業例 |
|---|---|---|
| 雛形 | T001 | T002のWrapper配置とT003のJava起動クラス・テスト |
| US1 登録 | T008 | T009・T010のHTTP契約と同時登録のテスト。テスト作成後はT011の永続化とT012の入力DTO |
| US1 セッション | T015 | T016・T017の共有セッションとフォームのテスト。テスト作成後はT018のDB・設定とT019の本人検索 |
| US2 発行 | T021 | T022・T023・T024の認可、交換、発行結果のテスト。テスト作成後はT025・T026・T027のクライアント設定、鍵、認可状態の保存 |
| US3 JWT検証 | T031 | T032とT033のテスト。T034完了後はT035のJWT検証とT036の401応答 |
| US4 所有者照合 | T038 | T039のURL所有者の検証とT040の個別タスク可視性の検証 |

## 実装戦略

最初の練習はT001〜T004。本人認証を試せる最初の機能単位（MVP）はT001〜T021で、登録から複数号機でのログアウトまでをブラウザで実演できる。続いてUS2でPostmanがトークンを取得し、US3でタスクAPIが受け付け、US4で本人のタスク操作がそろう。SCRUM-34全体の完了はT048で判断する。
