In the following, potential ways to implement multiple accounts (#88) are listed for AWS and Azure respectively.
They are either applicable (:heavy_check_mark:) or not (:x:) in the context of the clouditor.

Goal: Account A (e.g. DEV account) wants to allow Account B (clouditor account) read access to A's resources

# AWS
## :heavy_check_mark: Assuming Roles
Steps:
1. A creates a role with
1. The Security Token Session (STS)
1. 



Note: AWS Organizations isn't necessary

## :x: AWS Resource Access Manager
## :x: AWS Config
## AWS Organizations
## Roles vs resource-based policies
https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_compare-resource-policies.html
# Azure