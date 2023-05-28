認証（Authentication）Who you are
認可（Authorization）What you can do

# AWS IAM
- Principal　User,Role,AppなどAWSにアクセスする主体のこと
- Request　どのリソースにどんなアクションを
- Access
- 認証　ユーザ名・パスワード、アクセスキー・シークレットキー
- 認可　許可されたユーザに一定のアクションを与える

- IAMポリシー リソースに対し、どんなアクションができるかを定義したルールのこと
- IAMグループ　ユーザの集合体であり階層化が可能

アタッチ先による分類

- アイデンティティベース（IAMユーザ、グループ、ロール
- リソースベースが

カスタマイズ方法による分類

- インラインポリシー
- 管理ポリシー　AWS管理ポリシー（AWSがデフォルトで用意しているポリシー）と、カスタマー管理ポリシー

- IAMユーザ　IAMで作成したユーザ
- IAMグループ　ユーザの集合体、階層化が可能
- IAMロール

AssumeRole
PassRole

# AWS Key Management Service
暗号化キーの作成と制御を容易にするマネージドサービス
CMK（Customer Master Key）でキーを生成・管理する

カスタマー管理のCMK、AWSユーザが作成管理
AWS管理のCMK　AWSが作成、管理する

３６５日に１度、キーマテリアルをローテーションする、古いキーマテリアルも保存される

# AWS Certificate Manager

Webサイトやアプリケーションを保護するSSL/TLS証明書を管理
CloudFront, Elastic Load Balancing, API Gatewayに証明書をインポートして登録できる

# Amazon Cognito

Webアプリケーションやモバイルアプリケーションのサインイン機能
サインアップ・サインインイベントをトリガーにAWS Lambda関数を実行、イベントロギングをS3に保存できる

# AWS Secrets Manager

データベースの認証情報やパスワードなどの任意のシークレット情報のライフサイクルを一元的に管理するサービス
API経由でシークレット情報を取得できる

# Amazon Macie

S3バケットに保存されたデータから機密データを検出


