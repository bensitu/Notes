# AWS 部署网络：从 HTTPS 入口到私有数据库

假设要把任务服务部署到 AWS：测试人员通过 HTTPS 访问，应用监听 8080，MySQL 监听 3306。沿这一次请求画出三段连接，就能决定子网怎么分、路由指向哪里、每个安全组允许谁连接。下面的规划练习可以在纸上完成；最后一节供有现成测试 VPC 的读者核对配置。

先修与衔接：[Linux 与网络排错](Linux与网络排错.md) · [AWS CLI 与 S3 实践](AWS基础与CLI实践.md) · [部署、发布与回滚](部署发布与回滚.md)

## 在一个区域、两个可用区里分配地址

VPC 是一个区域中的虚拟网络。CIDR 的斜线后是网络前缀的位数，例如 10.20.0.0/16 包含 10.20.10.0/24。每个子网从 VPC 地址范围中取一段互不重叠的地址，只属于一个可用区。下面为每层在两个可用区各留一个子网。

![HTTPS 443 进入公有 ALB，应用在私有子网接收 TCP 8080，再经 TCP 3306 连接 RDS。每层横跨 A、B 两个可用区的子网。](Resources/diagrams/aws-vpc-request.svg)

纵向跟随一次请求经过的三个端口，横向对照同一层在两个可用区的地址范围。

| 层 | 可用区 A | 可用区 B | 放什么 |
| --- | --- | --- | --- |
| 入口 | 10.20.0.0/24 | 10.20.1.0/24 | 面向互联网的应用程序负载均衡器（ALB），启用这两个可用区 |
| 应用 | 10.20.10.0/24 | 10.20.11.0/24 | 作为 ALB 目标的应用实例，使用私有地址 |
| 数据 | 10.20.20.0/24 | 10.20.21.0/24 | RDS 的数据库子网组使用这两个子网，数据库关闭公网访问 |

把两个子网放进 DB 子网组只确定了数据库可放置的位置，数据库是否以 Multi-AZ 方式运行另行配置。[VPC 与子网](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) · [RDS 的子网组](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)

## 看路由表判断流量走向

本例各路由表都有 10.20.0.0/16 指向 local 的路由，用于 VPC 内部通信。入口子网的路由表还包含 0.0.0.0/0 指向已挂载的互联网网关（IGW），因此它是公有子网。应用和数据子网没有通往 IGW 的直接路由。子网没有显式关联路由表时，使用 VPC 的主路由表。

**纸上练习。** 假设应用地址为 10.20.10.8，数据库地址为 10.20.21.9。数据库地址匹配 /16 的 local 路由，即使应用子网没有默认出口也可以走这条路。若还要从应用下载公网更新，可为私有子网单独规划 NAT 出口。如果只需访问同区域 S3，可评估 S3 网关终端节点及其路由表关联。访问 S3 仍需相应的身份和资源权限。[S3 网关终端节点](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

## 为三段连接匹配安全组

浏览器向 ALB 的 HTTPS 监听器发起连接。监听器使用与域名匹配的证书，按规则向目标组中的应用发起第二段连接。应用才是第三段数据库连接的发起方。下表中的组名分别代表关联到 ALB、应用和数据库的安全组；实际配置中选择对应的组 ID。

| 连接 | 发起方需要的出站方向 | 接收方需要的入站规则 |
| --- | --- | --- |
| 测试人员 → ALB | 客户端网络能连接入口的 TCP 443 | ALB 组允许测试人员公网出口 CIDR 到 TCP 443 |
| ALB → 应用 | ALB 组允许到应用组的 TCP 8080 | 应用组允许来自 ALB 组的 TCP 8080 |
| 应用 → RDS MySQL | 应用组允许到数据库组的 TCP 3306 | 数据库组允许来自应用组的 TCP 3306 |

安全组是有状态的，已允许连接的返回流量会自动放行。健康检查也由 ALB 发起：本例把目标组健康检查设在同一端口 8080，并选择无需会话即可按预期返回成功状态的路径。如果检查一直超时，依次核对目标端口、实例是否监听可达的私有接口、两端的安全组和子网网络 ACL。若已收到 404，则先检查健康检查路径和应用路由。[ALB 监听与目标](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html) · [ALB 安全组](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)

## 在已有测试环境核对规划

有练习环境时，请管理员提供区域、VPC ID、应用安全组 ID，并为用于观察网络的角色授予 ec2:DescribeSubnets、ec2:DescribeRouteTables 和 ec2:DescribeSecurityGroups。按 CLI 笔记配置对应角色，本例将其命名为 notes-network。把下面三个变量替换为分配到的值。之前练习的 S3 权限只覆盖 S3 操作。

~~~powershell
$region = 'ap-northeast-1'
$vpc = 'vpc-0123456789abcdef0'
$appGroup = 'sg-0123456789abcdef0'
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$vpc" --query 'Subnets[].{Id:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock}' --profile notes-network --region $region
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$vpc" --query 'RouteTables[].{Id:RouteTableId,Links:Associations,Routes:Routes}' --profile notes-network --region $region
aws ec2 describe-security-groups --group-ids $appGroup --query 'SecurityGroups[0].{Inbound:IpPermissions,Outbound:IpPermissionsEgress}' --profile notes-network --region $region
~~~

选一个子网 ID，在 Links 中找到它显式关联的路由表，或找到标记 Main 的主表。查看 Routes 中本地网段与默认路由的目标，再在安全组输出中核对协议、端口和对端组 ID。上面的三条查询只读取已有配置。若另外搭建真实环境，ALB、NAT 网关和 RDS 等会产生费用，应按自己的资源清单核对使用和释放情况。[路由表查询](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-route-tables.html) · [安全组规则](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
