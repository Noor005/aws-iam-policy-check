# AWS Security Automation with Terraform, Checkov, GitHub Actions, and OIDC

[![Terraform IAM Check](https://github.com/Noor005/aws-iam-policy-check/actions/workflows/iam-check.yml/badge.svg)](https://github.com/Noor005/aws-iam-policy-check/actions/workflows/iam-check.yml)
[![Secure S3 OIDC Deployment](https://github.com/Noor005/aws-iam-policy-check/actions/workflows/oidc-secure-s3.yml/badge.svg)](https://github.com/Noor005/aws-iam-policy-check/actions/workflows/oidc-secure-s3.yml)

This cloud security lab demonstrates two complementary controls:

1. **Shift-left security scanning:** Checkov detects an overly broad AWS IAM policy in Terraform before deployment.
2. **Keyless cloud deployment:** GitHub Actions uses OpenID Connect (OIDC) to obtain short-lived AWS credentials, deploy a secure S3 bucket, verify its controls, and remove the lab resources.

No long-lived AWS access keys are stored in GitHub.


## Architecture

`GitHub Actions` → `GitHub OIDC token` → `AWS IAM role` → `Terraform deployment` → `Secure S3 bucket`


The IAM trust relationship is restricted to this repository and the `main` branch. The AWS permissions policy is scoped to the lab bucket.

## Security controls demonstrated

| Control | Implementation | Verified result |
|---|---|---|
| Static analysis | Checkov scans Terraform in GitHub Actions | Wildcard IAM resource detected and corrected |
| Keyless authentication | GitHub OIDC and `sts:AssumeRoleWithWebIdentity` | Temporary AWS session created successfully |
| Branch restriction | IAM trust condition permits only `main` | Feature-branch assumption attempt denied |
| Least privilege | Resource-scoped S3 deployment policy | Workflow limited to the lab bucket |
| Public access protection | All four S3 Block Public Access options | All values returned `true` |
| Encryption at rest | S3 server-side encryption | `AES256` verified |
| Data resilience | S3 versioning | `Enabled` verified |
| Cost and cleanup control | Terraform destroy and AWS CLI validation | Bucket removal confirmed |

## 1. IAM policy scan with Checkov

The initial Terraform policy allowed `s3:GetObject` with `Resource = "*"`. Checkov flagged the policy under rule `CKV_AWS_355`. The policy was then restricted to objects in one example S3 bucket, and the GitHub Actions check passed.

| Test | IAM permission | Result |
|---|---|---|
| Before | `s3:GetObject` with `Resource = "*"` | Checkov flagged `CKV_AWS_355` |
| After | `s3:GetObject` scoped to one bucket's objects | GitHub Actions succeeded |

The scan required no AWS credentials or deployed resources.

![Checkov scan showing all four S3 Block Public Access checks passed](checkov-s3-public-access-passed.png)

## 2. Secure S3 deployment through GitHub OIDC

The [Terraform configuration](secure-s3/main.tf) creates an S3 bucket with:

- Block Public Access enabled in all four settings
- SSE-S3 encryption using `AES256`
- Versioning enabled

The [OIDC deployment workflow](.github/workflows/oidc-secure-s3.yml):

1. Checks out the repository and configures Terraform.
2. Requests a GitHub OIDC token.
3. Assumes a repository- and branch-restricted AWS IAM role.
4. Runs Terraform format, initialization, validation, and planning checks.
5. Deploys the secure S3 bucket.
6. Verifies public-access blocking, encryption, and versioning with the AWS CLI.
7. Destroys the bucket and confirms that it no longer exists.

GitHub Actions receives only `contents: read` and `id-token: write` permissions for this workflow.

## Test results and evidence

### Authorized `main` deployment succeeded

The merged workflow successfully authenticated to AWS with OIDC and completed the deployment lifecycle.

![Secure S3 OIDC workflow completed successfully](docs/images/secure-s3-oidc-workflow-success.png)

### Deployment, verification, and cleanup passed

Every pipeline stage completed successfully, including temporary AWS authentication, Terraform deployment, verification, destruction, and cleanup.

![All Secure S3 OIDC pipeline stages passed](docs/images/secure-s3-oidc-pipeline-all-steps-passed.png)

### Live S3 controls were verified

The AWS CLI confirmed all four Block Public Access settings, SSE-S3 encryption, and versioning on the deployed bucket.

![S3 Block Public Access, encryption, and versioning verified](docs/images/secure-s3-security-controls-verified.png)

### Cleanup was confirmed

The workflow destroyed the temporary bucket and verified that it no longer existed.

![Secure S3 lab bucket cleanup confirmed](docs/images/secure-s3-oidc-cleanup-confirmed.png)

### Unauthorized branch access was denied

A manual workflow run from `oidc-secure-s3-deployment` failed at `sts:AssumeRoleWithWebIdentity`, as designed. This negative test confirmed that the IAM trust policy permits the approved `main` branch and rejects an unapproved branch before any AWS resource is created.

![Unauthorized GitHub branch denied by the AWS OIDC trust policy](docs/images/oidc-unauthorized-branch-denied.png)

## Repository structure

```text
.
├── .github/workflows/
│   ├── iam-check.yml
│   └── oidc-secure-s3.yml
├── docs/images/
├── secure-s3/
│   └── main.tf
├── main.tf
└── README.md
```

## Skills demonstrated

- AWS IAM and least-privilege policy design
- AWS STS and GitHub OIDC federation
- Amazon S3 security controls
- Terraform infrastructure as code
- Checkov static analysis
- GitHub Actions CI/CD
- Secure credential management
- Positive and negative security testing
- Automated resource verification and cleanup

## Scope

This is a controlled portfolio lab. The S3 bucket is created temporarily, tested, and automatically destroyed. The workflow masks the AWS account ID in its logs, and the published screenshots do not expose credentials or sensitive account information.
