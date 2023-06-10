# AWS Organizations

複数のアカウントを階層構造で管理できるサービス、
OU (Organizaion Unit)を作成しAWSアカウントを紐づけて管理、
SCP (Service Control Policy)によってOU単位でポリシー設定、上位でDenyしたものは下位でもDeny、上位でAllowしたものでも下位でDenyできる
一括請求管理（Consolidated Billing）で請求書をひとつにできる

# CloudFormation StackSets

StackSetsを使うことで個々のユーザにIAMロールを指定する必要がない

# AWS CloudTrail

OUのすべてのアカウントの証跡を取得できる
いつ、だれが、なにをしたのかを記録、
管理イベント（セキュリティグループの設定、デバイス登録）、データイベント（S3バケットへの操作、Lambda関数の実行）

# AWS Service Catalog

# AWS Control Tower

# Amazon CloudWatch

運用監視サービス、

1. CloudWatch Logs　保存期間は1日～10年間、無制限に設定可能、
2. CloudWatch Events　イベントとルール（メトリクスが閾値を超えた）に基づき、ターゲット（AWSリソース）に対しアクションを起こす
3. CloudWatch Alarms
4. CloudWatch Logs Insights クエリ言語で検索・分析
5. CloudWatch Dashboards

# AWS Config

AWSリソースの構成変更、Ec2インスタンス上のソフトウェア設定変更、セキュリティグループの関連付け変更などをログとして取得するサービス、
Configルールを設定して準拠状況を確認できる

リソース間の関連性を追跡し、変更する前にリソースの依存関係を確認するAWSリソースの構成管理ツール
AWSリソースに変更が発生した場合に、リソース設定の履歴をすばやく確認して、過去の任意の時点でリソースがどのように設定されていたかを確認できる

# AWS License Manager

ライセンスの使用状況、期限、などを管理・可視化
License Manager自体は無料

# AWS Systems Manager

AWSおよびオンプレミスを含むハイブリッド環境向けのオペレーションハブ
AWSで利用しているインフラストラクチャを可視化し、制御するためのサービス

SSM Agent　オンプレミスサーバにインストールすることでSystems Managerから管理可能に
Session Manager
Run Command
State Manager
Patch Manager
Quick Setup

# AWS Health

パフォーマンス変更や障害があった場合情報提供する。
AWS Personal Health Dashboardでユーザが影響を受けているものを確認できる

# AWS CloudFormation

AWSおよびサードパティのリソースをテンプレートに定義し、モデル化、プロビジョニング、管理を自動化

# AWS Budgets

予算の閾値を超える・超えそうな場合にアラートを出す

# AWS Cost Explorer

各リソースのコストや使用状況が確認可能、
日付範囲に未来の日付を含めることでコスト予測

