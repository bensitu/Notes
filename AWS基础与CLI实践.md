# AWS 入门：配置 CLI 并读取 S3 对象信息

发布包放在 Amazon S3 后，怎样确认自己连的是测试账号、看到的是预期文件？本练习从登录开始，核对账号和角色，然后查询一个已有对象的大小。使用 PowerShell、AWS CLI v2，以及管理员分配的 IAM Identity Center 访问权限。

先读 [AWS 身份、角色与 S3 权限](AWS身份角色与S3权限.md)，核对门户分配和练习文件所需的权限。准备把应用部署到云上时，可接着读 [AWS 部署网络与 VPC](AWS部署网络与VPC基础.md)。

## 先分清账号、区域和资源

AWS 账号是资源归属与权限管理的边界。区域（Region）是部署资源的地理区域，一个区域包含多个可用区（AZ）。例如 EC2 实例运行在某个可用区，S3 通用桶在指定区域创建。VPC 用来规划应用的网络，RDS 可以托管关系型数据库，CloudWatch 可查看服务指标及已采集的日志。

向管理员取得访问门户的 Start URL、SSO 区域、测试账号 ID、可用角色，以及练习桶的名称、区域和前缀。请使用已有的私有通用桶，在指定前缀下准备一个大小已知的小文件。S3 将对象标识为桶名和完整键名，键名区分大小写，斜线也是键名的一部分。

## 建立 CLI 配置并验证身份

按[官方安装说明](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)安装 CLI v2。运行向导，给 SSO 会话取名，输入门户地址和 SSO 区域，按提示在浏览器授权，选择分配给你的账号与角色。CLI 默认客户端区域填练习桶所在区域，它可以与 SSO 区域不同。输出格式选 json。

~~~powershell
aws --version
aws configure sso --profile notes-lab
aws sts get-caller-identity --profile notes-lab --query '{Account:Account,Arn:Arn}' --output json
aws configure get region --profile notes-lab
~~~

第一条应显示 aws-cli/2。对照返回的 Account、Arn 中的角色和最后一条输出的区域，三者符合练习环境再继续。命名配置保存在用户目录的 .aws/config 中。后续会话过期时运行下面的命令重新登录。SSO 为 CLI 提供临时凭证，无需将访问密钥写入项目。

~~~powershell
aws sso login --profile notes-lab
~~~

## 列出练习前缀并核对一个对象

用实际桶名和授权前缀替换示例值。角色需要对该桶有 s3:ListBucket 权限，可用 s3:prefix 条件限制列举范围。下面将每页大小和输出总数都限制为五个对象。查询会产生 S3 请求费用。

~~~powershell
$bucket = 'your-practice-bucket'
$prefix = 'training/'
aws s3api list-objects-v2 --bucket $bucket --prefix $prefix --page-size 5 --max-items 5 --query 'Contents[].{Key:Key,Bytes:Size}' --profile notes-lab
~~~

从列表中选一个练习文件，把完整的 Key 填入下面的变量。head-object 需要该对象的 s3:GetObject 权限。响应只包含元数据，可以在不下载文件的情况下比较 Bytes 与列表中的大小。

~~~powershell
$key = 'training/example.txt'
aws s3api head-object --bucket $bucket --key $key --query '{Bytes:ContentLength,Modified:LastModified}' --profile notes-lab
~~~

## 根据结果排查

| 现象 | 下一步 |
| --- | --- |
| 身份查询成功，列举被拒绝 | 核对角色、桶策略以及请求中的前缀是否符合授权条件。身份查询成功只验证调用者身份。 |
| 列表为空 | 核对桶名、前缀的大小写和末尾斜线，确认文件已放在此前缀下。 |
| 能列举，但对象查询返回 403 或 404 | 从列表复制完整键名，检查对象读取权限。缺少列举权限时，不存在的对象也可能返回 403。 |

练习只查询已有对象，结束时无需清理云资源。接下来可以把已核对的对象与[部署、发布与回滚](部署发布与回滚.md)中的发布记录对应起来。

官方参考：[SSO 配置向导](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) · [列举对象](https://docs.aws.amazon.com/cli/latest/reference/s3api/list-objects-v2.html) · [读取对象元数据](https://docs.aws.amazon.com/cli/latest/reference/s3api/head-object.html)
