# AWS IAM Policy Check with Terraform and GitHub Actions

This cloud security lab uses Checkov to scan a Terraform-defined AWS IAM
policy for overly broad S3 permissions. The GitHub Actions workflow runs
on pushes and pull requests.

## What I tested

| Test | IAM permission | Result |
|---|---|---|
| Before | `s3:GetObject` with `Resource = "*"` | Checkov flagged the policy under rule `CKV_AWS_355`. |
| After | `s3:GetObject` scoped to objects in one example S3 bucket | The GitHub Actions workflow succeeded. |

The workflow scanned the Terraform source before deployment. The lab
required no AWS credentials or deployed resources.

## Secure S3 with Terraform and Checkov

I added a [Terraform configuration](secure-s3/main.tf) for an S3 bucket with Block Public Access, SSE-S3 encryption, and versioning.

`terraform validate` passed locally. In GitHub Actions, Checkov passed all four S3 Block Public Access checks, with zero failures and zero skipped checks.

![Checkov scan showing all four S3 Block Public Access checks passed](checkov-s3-public-access-passed.png)

Scope: I validated the Terraform configuration locally and verified all four S3 Block Public Access settings with Checkov in GitHub Actions. Live deployment and verification in AWS are planned as a follow-up.
