# AWS 入門：CLI の設定と S3 オブジェクト情報の取得 :id=h-169258688df6

Amazon S3 に置いたリリース用ファイルが、想定したテストアカウントにあるか確かめましょう。サインインしてアカウントとロールを確認し、既存オブジェクトのサイズを取得します。PowerShell、AWS CLI v2、管理者が IAM Identity Center で割り当てたアカウントへのアクセス権を使います。

先に [AWS の ID、ロール、S3 の権限](AWS身份角色与S3权限.md)でポータルの割り当てと演習ファイルに必要な権限を確認します。アプリをクラウドに配置するときは [AWS のデプロイネットワークと VPC](AWS部署网络与VPC基础.md)に進みます。

## アカウント、リージョン、リソースを確認する :id=h-5290372fdbc6

AWS アカウントはリソースの所有と権限管理の単位です。リージョンは地理的な領域で、それぞれに複数のアベイラビリティーゾーン（AZ）があります。EC2 インスタンスは特定の AZ で稼働し、S3 の汎用バケットはリージョンを指定して作成します。アプリのネットワークを設計するなら VPC、マネージドなリレーショナルデータベースには RDS、サービスのメトリクスや収集済みログの確認には CloudWatch を使います。

管理者にアクセスポータルの Start URL、SSO リージョン、テスト用のアカウント ID とロール、演習用バケット名、リージョン、プレフィックスを確認します。既存の非公開の汎用バケットを使い、指定プレフィックスにサイズがわかる小さなファイルを用意してください。S3 はバケット名と完全なキーでオブジェクトを識別します。キーは大文字と小文字を区別し、スラッシュもキーの一部です。

## 名前付きプロファイルを設定して認証情報を確認する :id=h-f355330bd92a

[公式のインストール手順](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)で CLI v2 を導入します。ウィザードで SSO セッションに名前を付け、ポータル URL と SSO リージョンを入力し、ブラウザーで認証して割り当てられたアカウントとロールを選びます。クライアントの既定リージョンにはバケットのリージョンを指定します。SSO リージョンとは異なる場合があります。出力形式には json を指定します。

~~~powershell
aws --version
aws configure sso --profile notes-lab
aws sts get-caller-identity --profile notes-lab --query '{Account:Account,Arn:Arn}' --output json
aws configure get region --profile notes-lab
~~~

最初のコマンドで aws-cli/2 と表示されることを確認します。Account、Arn 内のロール、最後に表示されたリージョンを演習環境の情報と照合します。プロファイルはユーザーディレクトリの .aws/config に保存されます。セッションが切れたら次のコマンドで再度ログインします。CLI は SSO から一時認証情報を取得するため、プロジェクト内にアクセスキーを置く必要はありません。

~~~powershell
aws sso login --profile notes-lab
~~~

## 演習用プレフィックスを一覧し、オブジェクトを確認する :id=h-86311c155155

例のバケット名とプレフィックスを割り当てられた値に置き換えます。ロールには対象バケットの s3:ListBucket 権限が必要です。ポリシーの s3:prefix 条件で一覧できる範囲を制限できます。次のコマンドではページサイズと出力件数をそれぞれ最大 5 件に制限します。S3 のリクエスト料金が適用されます。

~~~powershell
$bucket = 'your-practice-bucket'
$prefix = 'training/'
aws s3api list-objects-v2 --bucket $bucket --prefix $prefix --page-size 5 --max-items 5 --query 'Contents[].{Key:Key,Bytes:Size}' --profile notes-lab
~~~

一覧から演習ファイルを一つ選び、完全な Key を次の変数に指定します。head-object にはそのオブジェクトに対する s3:GetObject 権限が必要です。メタデータだけを取得するので、ファイルをダウンロードせずに Bytes を一覧のサイズと照合できます。

~~~powershell
$key = 'training/example.txt'
aws s3api head-object --bucket $bucket --key $key --query '{Bytes:ContentLength,Modified:LastModified}' --profile notes-lab
~~~

## 結果をもとに原因を調べる :id=h-559f179e5b22

| 現象 | 次に確認すること |
| --- | --- |
| 認証情報は確認できたが一覧取得が拒否される | ロール、バケットポリシー、指定プレフィックスが許可条件に合うか確認します。認証情報の確認でわかるのは呼び出し元の身元です。 |
| 一覧が空 | バケット名、プレフィックスの大文字・小文字と末尾のスラッシュ、指定した場所にファイルがあるかを確認します。 |
| 一覧は取得できるが個別の照会が 403 または 404 になる | 一覧から完全なキーをコピーし、読み取り権限を確認します。一覧取得権限がない場合、存在しないオブジェクトでも 403 になることがあります。 |

既存オブジェクトを照会する演習なので、終了後に削除するクラウドリソースはありません。次に、確認したオブジェクトと[デプロイとロールバック](部署发布与回滚.md)で扱うリリース記録を照合してみましょう。

公式資料：[SSO の設定手順](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) · [オブジェクトの一覧取得](https://docs.aws.amazon.com/cli/latest/reference/s3api/list-objects-v2.html) · [オブジェクトのメタデータ取得](https://docs.aws.amazon.com/cli/latest/reference/s3api/head-object.html)
