# AWS 身份、角色与 S3 权限

第一次运行 S3 命令之前，要先回答三个问题：以谁的身份操作、在哪个 AWS 账号操作、这个身份能对哪些对象做什么。本篇为[使用 CLI 读取 S3 对象](AWS基础与CLI实践.md)准备访问条件。先在纸上判断文末的三个请求，再到分配给你的练习账号验证。

## 从门户登录到角色会话

这里使用组织已启用的 IAM Identity Center。你以自己的用户身份登录。管理员把用户或组、目标账号和权限集关联起来。权限集是一组授予哪些操作的规则模板，Identity Center 在目标账号中配置对应的 IAM 角色。选择该账号与角色后，CLI 使用临时凭证发起请求。[权限集与账号分配](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)

![通过账号分配和权限集取得角色会话后，列举前缀检查桶权限，读取对象元数据检查对象权限。](Resources/diagrams/aws-s3-role.svg)

沿左支可以解释为什么命令里要写前缀；沿右支可以找到 head-object 实际检查的权限。两次调用使用同一个角色会话。

| 谁来准备 | 练习开始前确认什么 |
| --- | --- |
| 管理员 | 在测试账号准备一个私有 S3 通用桶和一个小文件，例如 training/example.txt。给学习者所在组分配练习权限集，并告知门户 Start URL、SSO 区域、账号 ID、权限集名称、桶名和桶所在区域。 |
| 学习者 | 确认能在门户看到指定账号与角色。按 CLI 笔记创建本机配置 notes-lab，用 get-caller-identity 核对返回的 Account 和 Arn，再查询练习桶。 |

notes-lab 是本机给一组 CLI 设置起的名字。即使两个人都使用这个名字，他们实际承担的角色也可能不同。若门户内没有目标账号，先让管理员核对用户或组的分配；更改本机配置名不会授予账号访问权。

## 读一份只允许练习范围的策略

下面是给管理员参考的**基于身份的策略**，可作为专用权限集的内联策略。假设角色和桶属于同一测试账号，使用标准 AWS 分区，练习文件采用 S3 托管密钥加密。把两处 your-practice-bucket 换成实际桶名。Version 是 IAM 策略语言版本，Resource 用 ARN 标识授权对象。

~~~json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTrainingPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::your-practice-bucket",
      "Condition": {
        "StringEquals": { "s3:prefix": "training/" }
      }
    },
    {
      "Sid": "ReadTrainingObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-practice-bucket/training/*"
    }
  ]
}
~~~

第一条在**桶**上授权。调用 list-objects-v2 时必须显式传入前缀 training/ 才匹配这个条件，响应可包含这个前缀下的多级键。第二条在**对象**上授权。head-object 查询元数据需要 s3:GetObject，这项权限也允许读取对象内容，所以应使用普通练习文件。[S3 前缀条件](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazon-s3-policy-keys.html) · [HeadObject 所需权限](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html)

## 预测结果，再去 CLI 验证

假设已登录、对象存在、只有上面的授权且没有其他限制。先盖住右栏，根据每个请求的动作、资源和条件判断结果。第二行也说明了为什么相同角色可以读取某个文件，却无法浏览整个桶。

| 对练习桶发出的请求 | 预期结果与原因 |
| --- | --- |
| list-objects-v2，前缀是 training/ | 成功。桶 ARN、动作和前缀条件都匹配。 |
| list-objects-v2，省略前缀 | AccessDenied。请求没有匹配第一条的条件。 |
| head-object，键是 training/example.txt | 成功。对象 ARN 匹配第二条，返回大小等元数据。 |

按[CLI 与 S3 练习](AWS基础与CLI实践.md)执行第一和第三个请求。如果身份正确但结果与表格不同，记录操作、桶名、键或前缀，以及错误码，供管理员核对角色策略、桶策略和组织限制。适用的显式拒绝会覆盖允许。操作结束后，练习者只需保留配置供下次登录；临时分配给学习组的权限由管理员按需收回。[IAM 策略求值](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
