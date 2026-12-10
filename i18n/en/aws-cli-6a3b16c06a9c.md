# Getting started with AWS CLI and Amazon S3 :id=h-169258688df6

How can you check that a release artifact in Amazon S3 is in the expected test account? Sign in, verify your account and role, then look up the size of an existing object. You need PowerShell, AWS CLI v2 and an AWS account assignment through IAM Identity Center.

Start with [AWS identities, roles and S3 permissions](AWS身份角色与S3权限.md) to check portal assignments and access to the practice file. For application deployment, continue to [AWS deployment networking and VPCs](AWS部署网络与VPC基础.md).

## Identify the account, region and resource :id=h-5290372fdbc6

An AWS account defines a boundary for resource ownership and permissions. A Region is a geographic area with multiple Availability Zones (AZs). An EC2 instance runs in an AZ, while an S3 general purpose bucket is created in a Region. Use a VPC to define the application network, RDS to run a managed relational database, and CloudWatch to view service metrics and collected logs.

Ask the administrator for the portal Start URL, SSO Region, test account ID and role, plus the practice bucket name, Region and prefix. Use an existing private general purpose bucket with a small file of known size under that prefix. S3 identifies the object by its bucket and full, case-sensitive key, including any slashes.

## Configure a named profile and verify your identity :id=h-f355330bd92a

Install CLI v2 using the [installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). In the wizard, name the SSO session, enter the portal URL and SSO Region, authorize in the browser, and select your assigned account and role. Set the default client Region to the bucket’s Region, which can differ from the SSO Region. Choose json for output.

~~~powershell
aws --version
aws configure sso --profile notes-lab
aws sts get-caller-identity --profile notes-lab --query '{Account:Account,Arn:Arn}' --output json
aws configure get region --profile notes-lab
~~~

The first command should report aws-cli/2. Compare Account, the role in Arn and the Region printed by the last command with the lab details. The named profile is stored in .aws/config under your user directory. When the session expires, sign in again with the command below. SSO provides temporary credentials without storing access keys in the project.

~~~powershell
aws sso login --profile notes-lab
~~~

## List the practice prefix and inspect an object :id=h-86311c155155

Replace the sample bucket and prefix with your assigned values. The role needs s3:ListBucket on the bucket. A policy can restrict listing with the s3:prefix condition. The command limits both the page size and the output to five objects. S3 request charges apply.

~~~powershell
$bucket = 'your-practice-bucket'
$prefix = 'training/'
aws s3api list-objects-v2 --bucket $bucket --prefix $prefix --page-size 5 --max-items 5 --query 'Contents[].{Key:Key,Bytes:Size}' --profile notes-lab
~~~

Choose a practice file from the listing and put its full Key in the variable below. The role needs s3:GetObject on the object for head-object. The response contains metadata, so you can compare Bytes with the size in the listing without downloading the file.

~~~powershell
$key = 'training/example.txt'
aws s3api head-object --bucket $bucket --key $key --query '{Bytes:ContentLength,Modified:LastModified}' --profile notes-lab
~~~

## Troubleshoot the result :id=h-559f179e5b22

| Symptom | Next check |
| --- | --- |
| Identity check succeeds but listing is denied | Check the role, bucket policy and requested prefix against the permission conditions. The identity check only confirms who made the call. |
| Listing is empty | Check the bucket name, prefix case and trailing slash. Confirm that the file is under that prefix. |
| Listing works but object lookup returns 403 or 404 | Copy the full key from the listing and check object read permissions. An absent object can also return 403 when the caller lacks list permission. |

The exercise only reads existing objects, so there are no cloud resources to clean up. Next, match the object you inspected to a release record as described in [deployment and rollback](部署发布与回滚.md).

References: [SSO configuration wizard](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) · [List objects](https://docs.aws.amazon.com/cli/latest/reference/s3api/list-objects-v2.html) · [Read object metadata](https://docs.aws.amazon.com/cli/latest/reference/s3api/head-object.html)
