# AWS deployment networking: from HTTPS to a private database :id=h-904179741bae

Suppose you are deploying the task service on AWS. Testers use HTTPS, the application listens on 8080 and MySQL listens on 3306. Trace the three connections to decide where to place subnets, where routes point and which peers each security group permits. Work through the design on paper, then optionally compare it with an existing test VPC in the last section.

Related reading: [Linux and network troubleshooting](Linux与网络排错.md) · [AWS CLI and S3](AWS基础与CLI实践.md) · [Deployment and rollback](部署发布与回滚.md)

## Allocate addresses in one Region across two Availability Zones :id=h-4ec6e3a74180

A VPC is a virtual network in one Region. The number after the slash in a CIDR block is the network prefix length. For example, 10.20.0.0/16 contains 10.20.10.0/24. Each subnet has its own non-overlapping range from the VPC and belongs to one Availability Zone. Allocate one subnet per tier in each of two zones.

![HTTPS on port 443 reaches the public ALB, which connects to the private application on 8080. The app connects to RDS on 3306. Each tier has a subnet in zones A and B.](Resources/diagrams/aws-vpc-request.svg)

Follow the three ports down the page. Read across a tier to compare its address ranges in the two zones.

| Tier | Zone A | Zone B | What goes here |
| --- | --- | --- | --- |
| Ingress | 10.20.0.0/24 | 10.20.1.0/24 | An internet-facing Application Load Balancer (ALB), enabled in both zones |
| Application | 10.20.10.0/24 | 10.20.11.0/24 | Application instances registered as ALB targets, using private addresses |
| Data | 10.20.20.0/24 | 10.20.21.0/24 | A DB subnet group covering both subnets, with public access disabled on the RDS database |

The DB subnet group defines where RDS can place the database. Enabling a Multi-AZ deployment is a separate choice. [VPCs and subnets](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) · [RDS subnet groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)

## Follow traffic through the route table :id=h-c6617ec74cdc

In this design every route table has a local route for 10.20.0.0/16 to carry traffic within the VPC. The ingress subnets also have a 0.0.0.0/0 route to an attached internet gateway (IGW), making them public subnets. The application and data subnets have no direct route to the IGW. A subnet with no explicit table association uses the VPC’s main route table.

**On paper.** Give the application address 10.20.10.8 and the database address 10.20.21.9. The database address matches the /16 local route, which works even without a default outbound route on the application subnet. For public software updates, you can plan NAT egress for private subnets. If only same-Region S3 access is needed, consider an S3 gateway endpoint and its route table associations. Identity and resource permissions still govern S3 access. [S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

## Match security groups to the three connections :id=h-8868e02afbac

The browser connects to the ALB’s HTTPS listener. The listener uses a certificate matching the hostname and routes a second connection to the application target group. The application opens the third connection to the database. The group names below denote the groups attached to the ALB, application and database. Select their actual IDs in the configuration.

| Connection | Outbound path at the initiator | Inbound rule at the receiver |
| --- | --- | --- |
| Tester → ALB | Client network can reach the entrance on TCP 443 | ALB group allows TCP 443 from the testers’ public egress CIDR |
| ALB → application | ALB group allows TCP 8080 to the application group | Application group allows TCP 8080 from the ALB group |
| Application → RDS MySQL | Application group allows TCP 3306 to the database group | Database group allows TCP 3306 from the application group |

Security groups are stateful, so response traffic for an allowed connection is automatically permitted. The ALB also initiates health checks. Here the target group checks port 8080 on a path that returns the expected success status without a session. For a timeout, check the target port, that the process listens on a reachable private interface, both security groups and subnet network ACLs. For an actual 404, start with the health check path and application route. [ALB listeners and targets](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html) · [ALB security groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)

## Compare the plan with an existing test environment :id=h-d6f086613117

For an existing lab, obtain the Region, VPC ID and application security group ID from the administrator. The network inspection role needs ec2:DescribeSubnets, ec2:DescribeRouteTables and ec2:DescribeSecurityGroups. Configure its profile as in the CLI guide, using notes-network here. Replace all three variables with assigned values. The S3 grant in the earlier exercise covers S3 operations only.

~~~powershell
$region = 'ap-northeast-1'
$vpc = 'vpc-0123456789abcdef0'
$appGroup = 'sg-0123456789abcdef0'
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$vpc" --query 'Subnets[].{Id:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock}' --profile notes-network --region $region
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$vpc" --query 'RouteTables[].{Id:RouteTableId,Links:Associations,Routes:Routes}' --profile notes-network --region $region
aws ec2 describe-security-groups --group-ids $appGroup --query 'SecurityGroups[0].{Inbound:IpPermissions,Outbound:IpPermissionsEgress}' --profile notes-network --region $region
~~~

Pick a subnet ID and find its explicit association under Links, or locate the table marked Main. Check the targets for the local and default routes under Routes, then compare protocols, ports and peer group IDs in the security group output. These three commands only inspect existing configuration. Provisioning a real ALB, NAT gateway or RDS instance incurs charges. Track any such resources through use and cleanup. [Route table lookup](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-route-tables.html) · [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
