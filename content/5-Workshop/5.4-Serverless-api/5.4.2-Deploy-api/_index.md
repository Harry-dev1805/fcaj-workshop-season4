---
title: "Deploy the API stack"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

### 1. Build and Deploy `student-market-dev`

```powershell
sam build --template-file .\aws\iac\api.yaml --build-dir .\.aws-sam\build-api

sam deploy --template-file .\.aws-sam\build-api\template.yaml `
  --stack-name student-market-dev `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 `
  --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev MediaStackName=student-market-dev-media `
    SsmParameterPath=/student-market/dev/api SkipDatabaseSeed=true EnforceOriginVerify=false `
    "FrontendOrigins=http://localhost:3000"
```

#### Parameter Reference

| Parameter | Value | Explanation |
| --- | --- | --- |
| `MediaStackName` | `student-market-dev-media` | Imports `MediaBucketName`, `CloudFrontUrl`, and `AlertTopicArn` via `Fn::ImportValue`. |
| `SsmParameterPath` | `/student-market/dev/api` | Passed to `SSM_CONFIG_PATH` and loaded at cold start. |
| `SkipDatabaseSeed` | `true` | Migrations were already run manually via the Supabase session pooler (avoids running DB migrations on every cold start). |
| `EnforceOriginVerify` | `false` | Enabled in **Step 5.5** once CloudFront is configured to inject `X-Origin-Verify`. |
| `SubnetIds`, `SecurityGroupIds` | Empty | Keeps Lambda outside a VPC so no NAT Gateway is needed. |
| `GoogleClientId`, `EmailUsername` | Optional | Enables Google Sign-In and SMTP OTP emails. Without `EmailUsername`, `Email:LogOnly` defaults to logging OTPs to CloudWatch. |

---

### 2. Audit the Least-Privilege IAM Execution Role

Open **AWS Management Console → IAM → Roles** and locate the API Lambda execution role created by `student-market-dev`. Verify that its inline policies strictly allow only:
- `ssm:GetParametersByPath` scoped to `arn:aws:ssm:ap-southeast-1:<account>:parameter/student-market/dev/api*` and `kms:Decrypt` conditioned on `ssm.ap-southeast-1.amazonaws.com`.
- S3 actions on `<MediaBucketName>` strictly required for presigned uploads and object confirmation (`HeadObject`).
- `logs:CreateLogStream` and `logs:PutLogEvents` on its own CloudWatch Log Group.

Confirm **zero** `*FullAccess` AWS managed policies are attached.

---

### 3. Record Stack Outputs

```powershell
aws cloudformation describe-stacks --stack-name student-market-dev `
  --profile student-market --region ap-southeast-1 --query "Stacks[0].Outputs" --output table
```

Record **`ApiBaseUrl`** and **`ApiOriginDomain`** for **Steps 5.4.3 and 5.5**.

<!-- Placeholder: insert screenshots of API Gateway HTTP API, Lambda Configuration, and IAM Role policy from static/images/5-Workshop/5.4-Serverless-api/ -->
