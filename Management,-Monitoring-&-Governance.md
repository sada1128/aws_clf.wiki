* AWS Organizations

複数のアカウントを階層構造で管理できるサービス、
OU (Organizaion Unit)を作成しAWSアカウントを紐づけて管理、
SCP (Service Control Policy)によってOU単位でポリシー設定、上位でDenyしたものは下位でもDeny、上位でAllowしたものでも下位でDenyできる
一括請求管理（Consolidated Billing）で請求書をひとつにできる

* CloudFormation StackSets

StackSetsを使うことで個々のユーザにIAMロールを指定する必要がない

* AWS CloudTrail

OUのすべてのアカウントの証跡を取得できる

* AWS Service Catalog

* AWS Control Tower

* Amazon CloudWatch

運用監視サービス、

1. CloudWatch Logs
2. CloudWatch Events
3. CloudWatch Alarms
4. CloudWatch Logs Insights クエリ言語で検索・分析
5. CloudWatch Dashboards


