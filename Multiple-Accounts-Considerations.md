In the following, potential ways to implement multiple accounts (#88) are listed for AWS and Azure respectively.
They are either applicable (:heavy_check_mark:) or not (:x:) in the context of the clouditor.

Goal: Account A (e.g. DEV account) wants to allow Account B (CLOUDITOR account) read access to A's resources

# AWS
## :heavy_check_mark: Assuming Roles
Steps:
1. DEV creates a role, allowing ("Effect") the CLOUDITOR ("Principal") to assume the role ("Action")
1. DEV attaches the SecurityAudit policy to the role (no permissions otherwise due to the principle of least privilege)
1. DEV provides CLOUDITOR the link (e.g. https://signin.aws.amazon.com/switchrole?roleName=<ROLENAME_CREATED_IN_STEP1>&account=<ID_OF_PRINCIPAL>) or ARN (arn:aws:iam::<ID_OF_PRINCIPAL>:role/<ROLENAME_CREATED_IN_STEP1>) to switch roles
1. CLOUDITOR switches the role

Switching roles can be done via
* the [AWS console](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html),
* [AWS CLI](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-cli.html), or 
* [programmatically](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-api.html)

How it works (see also this [answer on stackoverflow](https://stackoverflow.com/a/50083442)):
* The Security Token Session (STS) provides the CLOUDITOR with temporary credentials consisting of an access key (beginning with ASIA), a secret, and additionally a security token
* The CLOUDITOR uses these credentials to switch to the role of DEV, which was created in step 1 and has the permissions from step 2



Note: AWS Organizations isn't necessary

## :x: [AWS Resource Access Manager](https://aws.amazon.com/ram/)
## :x: AWS Config
## AWS Organizations
## Roles vs resource-based policies
https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_compare-resource-policies.html
# Azure