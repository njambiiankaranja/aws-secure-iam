# aws-secure-iam

Least-privilege access control on AWS, written as Terraform. It creates an IAM group with a custom read-only CloudWatch policy and one example developer who gets their permissions only through that group.

## The idea

New AWS users are often given broad permissions because it is quicker, and that is how accounts end up with people who can change or delete things they only needed to look at. The principle of least privilege is the opposite: give each person only the actions they need and nothing else.

This project shows the standard way to do that for a developer who only needs to read monitoring data:

1. Put the permissions in a **group**, not on the person.
2. Write a **custom policy** that lists the exact actions allowed.
3. Add the person to the group.

## What it builds

Five resources:

| Resource | Name | Purpose |
|---|---|---|
| IAM group | `secure-iam-demo-developers-group` | Holds the developer permissions |
| IAM policy | `secure-iam-demo-cloudwatch-read-policy` | Allows read-only access to CloudWatch metrics and logs |
| Policy attachment | `dev_cloudwatch_attach` | Connects the policy to the group |
| IAM user | `alex-cloud-dev` | An example developer |
| Group membership | `dev_membership` | Puts the user in the group |

The name prefix comes from the `environment` variable (default `secure-iam-demo`).

## How the access works

```text
 alex-cloud-dev  --member of-->  developers group  --has-->  cloudwatch-read policy
```

The user has no permissions of its own. Everything comes from the group. To change what developers can do, you edit one policy, and to add another developer you add one membership.

### What the policy allows

```text
cloudwatch:Describe*   cloudwatch:Get*   cloudwatch:List*
logs:DescribeLogGroups   logs:DescribeLogStreams   logs:GetLogEvents
```

Every action is a read. Nothing here can create, change or delete a resource. IAM denies anything that is not explicitly allowed, so a user with only this policy cannot, for example, stop an instance or read an S3 bucket.

The policy uses `Resource = "*"`. Many CloudWatch read actions do not support limiting access to a single resource, so the narrowing here is done by the list of actions and not by the resource.

## Files

| File | What it holds |
|---|---|
| `providers.tf` | Terraform and AWS provider versions (`>= 1.0.0`, AWS provider `~> 5.0`) and the region |
| `variables.tf` | The `environment` variable used to name resources |
| `iam.tf` | The group, policy, attachment, user and membership |
| `outputs.tf` | `developer_group_arn`, `iam_user_name` and `custom_policy_arn` |

## Run it

```bash
terraform init
terraform plan
terraform apply
```

The outputs print the group ARN, the user name and the policy ARN. To remove everything:

```bash
terraform destroy
```

`terraform state list` after an apply shows the five resources above.

## What this project does not do yet

- **It has not been tested.** The user has no console password and no access keys, so nobody has signed in as `alex-cloud-dev` to confirm that reads work and writes are denied. The policy is written to do that, but this repository does not yet show it.
- **No MFA and no sign-in method.** The user exists, but there is no way to sign in as it.
- **No roles.** Real accounts mostly use roles that people or services assume temporarily. This project covers users and groups only.
- **State is stored locally.** `terraform.tfstate` lives on the machine that ran the apply, so it is not shared and can be lost. It is not committed to Git.
- **Region.** The provider is set to `eu-central-1`. IAM is global, so this does not affect the resources here.

## Planned next steps

- Add an S3 bucket with encryption, versioning and blocked public access.
- Add a `reader` role and a `writer` role with trust policies and least-privilege permissions on that bucket.
- Test them by assuming each role and recording what is allowed and what returns AccessDenied.
- Move the state to an S3 backend.