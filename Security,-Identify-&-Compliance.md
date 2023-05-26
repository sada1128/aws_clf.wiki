認証（Authentication）Who you are
認可（Authorization）What you can do

* AWS IAM
Principal　User,Role,AppなどAWSにアクセスする主体のこと
Request　どのリソースにどんなアクションを
Access
認証　ユーザ名・パスワード、アクセスキー・シークレットキー
認可　許可されたユーザに一定のアクションを与える

IAMポリシー　
アタッチ先による分類　アイデンティティベース（IAMユーザ、グループ、ロール）と、リソースベースがある
AWS管理ポリシー（AWSがデフォルトで用意しているポリシー）と、カスタマー管理ポリシー

IAMユーザ　IAMで作成したユーザ
IAMグループ　ユーザの集合体、階層化が可能
IAMロール

