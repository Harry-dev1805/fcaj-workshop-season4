---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8: Infrastructure as Code (CloudFormation, AWS CDK, SAM) & CI/CD Pipelines

### Week 8 Objectives:

* Automate repeatable AWS infrastructure provisioning using Infrastructure as Code (CloudFormation, AWS CDK, and AWS SAM).
* Design end-to-end CI/CD pipelines for automated testing, container/serverless builds, and zero-downtime deployments.
* Secure CI/CD workflows from GitHub to AWS using OpenID Connect (OIDC) short-lived credentials.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study AWS CloudFormation: YAML templates (`Parameters`, `Resources`, `Outputs`, intrinsic functions `Ref`/`Fn::Sub`), Stack lifecycle, Change Sets, and Drift Detection <br> - Write and deploy a parameterized VPC + S3 CloudFormation template | 02/11/2026 | 02/11/2026 | <https://000037.awsfcaj.com/> <br> <https://docs.aws.amazon.com/AWSCloudFormation/> |
| 3 | - Learn AWS CDK (TypeScript/Python) and AWS SAM: L1/L2/L3 Constructs, `cdk bootstrap`, `cdk synth`, `cdk diff`, `cdk deploy`, and `sam local invoke` <br> - Compare declarative templates (CloudFormation/SAM) vs programmatic IaC (AWS CDK) | 03/11/2026 | 03/11/2026 | <https://000038.awsfcaj.com/> <br> <https://000080.awsfcaj.com/> <br> <https://docs.aws.amazon.com/cdk/> <br> <https://docs.aws.amazon.com/serverless-application-model/> |
| 4 | - Study AWS CI/CD suite: AWS CodeConnections (GitHub integration), AWS CodeBuild (`buildspec.yml`), AWS CodeDeploy (In-place vs Blue/Green & Canary), and AWS CodePipeline <br> - Understand artifact caching and environment promotion (`dev` -> `staging` -> `prod`) | 04/11/2026 | 04/11/2026 | <https://000017.awsfcaj.com/> <br> <https://docs.aws.amazon.com/codepipeline/> |
| 5 | - Configure GitHub Actions with AWS IAM OIDC Identity Provider (eliminating long-lived IAM Access Keys in GitHub Secrets) <br> - **Practice:** Automate Hugo static site build/deploy and backend unit test + lint checks in GitHub Actions | 05/11/2026 | 05/11/2026 | <https://docs.github.com/actions> |
| 6 | - **Practice:** Provision an API Gateway + Lambda + DynamoDB stack via AWS CDK (`cdk deploy`) <br> - Test incremental stack updates via `cdk diff`, verify CloudFormation outputs, and clean up all stacks cleanly with `cdk destroy` | 06/11/2026 | 06/11/2026 | <https://000038.awsfcaj.com/> |

### Week 8 Achievements:

* Replaced manual Console click-ops with repeatable, version-controlled Infrastructure as Code templates using CloudFormation and AWS CDK.
* Tested local serverless debugging with SAM CLI and safe pre-deployment previews via CloudFormation Change Sets and `cdk diff`.
* Understood AWS native CI/CD orchestration (`CodeBuild` + `CodeDeploy` + `CodePipeline`) alongside GitHub Actions with OIDC federation for keyless AWS authentication.
* Successfully provisioned, updated, and torn down an entire serverless backend stack cleanly using `cdk deploy` and `cdk destroy`.
