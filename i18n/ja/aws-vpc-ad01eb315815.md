# AWS のデプロイネットワーク：HTTPS の入口からプライベートな DB まで :id=h-904179741bae

タスクサービスを AWS にデプロイする想定です。テスターは HTTPS を使い、アプリは 8080、MySQL は 3306 で待ち受けます。三つの接続を順にたどり、サブネットの配置、ルートの宛先、各セキュリティグループが許可する相手を決めます。設計は紙の上で試せます。既存のテスト用 VPC がある場合は最後の節で実際の設定と照合できます。

関連ノート：[Linux とネットワークの切り分け](Linux与网络排错.md) · [AWS CLI と S3](AWS基础与CLI实践.md) · [デプロイとロールバック](部署发布与回滚.md)

## 一つのリージョンの二つの AZ にアドレスを割り当てる :id=h-4ec6e3a74180

VPC は一つのリージョン内の仮想ネットワークです。CIDR のスラッシュ以降の数値はネットワークのプレフィックス長で、例えば 10.20.0.0/16 は 10.20.10.0/24 を含みます。各サブネットには VPC から重複しない範囲を割り当て、一つの AZ に配置します。この例では二つの AZ に各層のサブネットを一つずつ用意します。

![HTTPS 443 で公開 ALB に到達し、ALB はプライベートなアプリの 8080 に、アプリは RDS の 3306 に接続する。各層に AZ A と B のサブネットがある。](Resources/diagrams/aws-vpc-request.svg)

縦方向にリクエストが通る三つのポートを追い、横方向に同じ層の二つの AZ のアドレス範囲を比較します。

| 層 | AZ A | AZ B | 配置するもの |
| --- | --- | --- | --- |
| 入口 | 10.20.0.0/24 | 10.20.1.0/24 | インターネット向け Application Load Balancer（ALB）。両方の AZ を有効化 |
| アプリ | 10.20.10.0/24 | 10.20.11.0/24 | ALB のターゲットに登録するアプリインスタンス。プライベートアドレスを使用 |
| データ | 10.20.20.0/24 | 10.20.21.0/24 | 両サブネットを含む DB サブネットグループ。RDS データベースはパブリックアクセスを無効化 |

二つのサブネットを DB サブネットグループに含めると、RDS が配置できる場所が決まります。データベースのマルチ AZ 配置は別途設定します。[VPC とサブネット](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) · [RDS のサブネットグループ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)

## ルートテーブルで通信先をたどる :id=h-c6617ec74cdc

この例の各ルートテーブルには VPC 内通信に使う 10.20.0.0/16 宛ての local ルートがあります。入口サブネットにはアタッチ済みのインターネットゲートウェイ（IGW）への 0.0.0.0/0 もあり、パブリックサブネットになります。アプリとデータのサブネットには IGW への直接ルートがありません。ルートテーブルの明示的な関連付けがないサブネットには VPC のメインルートテーブルが適用されます。

**紙上演習。** アプリを 10.20.10.8、DB を 10.20.21.9 とします。DB のアドレスは /16 の local ルートに一致するので、アプリサブネットにデフォルトの出口がなくてもこの経路を使えます。パブリックな更新サーバーから取得する場合は、プライベートサブネットの NAT 経由の出口を設計できます。同じリージョンの S3 にだけアクセスする場合は、S3 ゲートウェイエンドポイントとルートテーブルの関連付けを検討できます。S3 へのアクセスには引き続き ID とリソースの権限が適用されます。[S3 ゲートウェイエンドポイント](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

## 三つの接続にセキュリティグループを対応させる :id=h-8868e02afbac

ブラウザーは ALB の HTTPS リスナーに接続します。リスナーはホスト名に合う証明書を使い、ルールに従ってターゲットグループのアプリに次の接続を行います。三つ目の DB 接続を開始するのはアプリです。表のグループ名は ALB、アプリ、DB に関連付けたセキュリティグループを表し、実際の設定では対応する ID を選びます。

| 接続 | 開始側の送信方向 | 受信側のインバウンドルール |
| --- | --- | --- |
| テスター → ALB | クライアントのネットワークから入口の TCP 443 に到達可能 | ALB グループでテスターの公開送信元 CIDR から TCP 443 を許可 |
| ALB → アプリ | ALB グループからアプリグループへ TCP 8080 を許可 | アプリグループで ALB グループから TCP 8080 を許可 |
| アプリ → RDS MySQL | アプリグループから DB グループへ TCP 3306 を許可 | DB グループでアプリグループから TCP 3306 を許可 |

セキュリティグループはステートフルなので、許可された接続への戻り通信は自動で許可されます。ヘルスチェックの開始側も ALB です。ここではターゲットグループのチェックにも 8080 を使い、セッションなしで期待する成功ステータスが返るパスを指定します。タイムアウトならターゲットポート、プロセスが到達可能なプライベートインターフェイスで待ち受けているか、両側のグループとサブネットのネットワーク ACL を確認します。404 を受信した場合はチェックのパスとアプリのルーティングから確認します。[ALB のリスナーとターゲット](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html) · [ALB のセキュリティグループ](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)

## 既存のテスト環境と設計を照合する :id=h-d6f086613117

演習環境がある場合は、管理者にリージョン、VPC ID、アプリのセキュリティグループ ID を確認します。ネットワークの参照用ロールには ec2:DescribeSubnets、ec2:DescribeRouteTables、ec2:DescribeSecurityGroups が必要です。CLI のノートに沿ってこのロールを設定し、ここでは notes-network と名付けます。以下の三つの変数を割り当てられた値に置き換えます。前の S3 演習で付与した権限は S3 操作が対象です。

~~~powershell
$region = 'ap-northeast-1'
$vpc = 'vpc-0123456789abcdef0'
$appGroup = 'sg-0123456789abcdef0'
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$vpc" --query 'Subnets[].{Id:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock}' --profile notes-network --region $region
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$vpc" --query 'RouteTables[].{Id:RouteTableId,Links:Associations,Routes:Routes}' --profile notes-network --region $region
aws ec2 describe-security-groups --group-ids $appGroup --query 'SecurityGroups[0].{Inbound:IpPermissions,Outbound:IpPermissionsEgress}' --profile notes-network --region $region
~~~

サブネット ID を一つ選び、Links で明示的な関連付けを探すか、Main が付いたメインルートテーブルを確認します。Routes でローカル宛てとデフォルトルートの転送先を調べ、グループの出力でプロトコル、ポート、対向グループ ID を照合します。この三つのコマンドは既存設定を参照します。別途 ALB、NAT ゲートウェイ、RDS などを実際に構築する場合は料金が発生するため、使用中のリソースと解放状況を一覧で確認します。[ルートテーブルの照会](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-route-tables.html) · [セキュリティグループのルール](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
