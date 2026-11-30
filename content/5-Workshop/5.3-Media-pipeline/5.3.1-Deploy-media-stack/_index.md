---
title: "Deploy the media stack"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

### 1. Build and Deploy with AWS SAM

```powershell
sam build --template-file .\aws\iac\media-pipeline.yaml --build-dir .\.aws-sam\build-media-pipeline

sam deploy --template-file .\.aws-sam\build-media-pipeline\template.yaml `
  --stack-name student-market-dev-media `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 `
  --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev EnableAuditLogging=true AlertEmail=<alert-email> `
    "FrontendOrigins=http://localhost:3000"
```

#### Key Stack Parameters

| Parameter | Value in This Step | Purpose |
| --- | --- | --- |
| `FrontendOrigins` | `http://localhost:3000` | Allowed browser origins for direct S3 POST (CORS). Updated to the Vercel production URL in Step 5.5/5.7. |
| `AlertEmail` | `<alert-email>` | Receives SNS subscription confirmation and CloudWatch alarm emails. |
| `EnableAuditLogging` | `true` | Provisions AWS CloudTrail (management + S3 data events) and an S3 audit log bucket. |
| `RawRetentionDays` | `7` (default) | Retention window before original uploads in `raw/` are purged. |
| `WebAclArn`, `ApiOriginDomain`, `OriginVerifySecret` | Empty for now | Wired together in **Step 5.5 (Edge Security)**. |

> **Important:** CloudFront provisioning takes several minutes. Open your `<alert-email>` inbox and click **Confirm subscription** on the AWS Notifications email so CloudWatch alarms can deliver alerts.

---

### 2. Inspect Stack Outputs

```powershell
aws cloudformation describe-stacks --stack-name student-market-dev-media `
  --profile student-market --region ap-southeast-1 --query "Stacks[0].Outputs" --output table
```

Record these output values for subsequent modules:
- `MediaBucketName`
- `CloudFrontBaseUrl`
- `CloudFrontDistributionArn`
- `AlertTopicArn`

---

### 3. Verify Security Settings (CLI & AWS Console)

#### CLI Check
```powershell
$bucket = "<MediaBucketName>"
aws s3api get-public-access-block --bucket $bucket --profile student-market --region ap-southeast-1
aws s3api get-bucket-versioning --bucket $bucket --profile student-market --region ap-southeast-1
aws s3api get-bucket-encryption --bucket $bucket --profile student-market --region ap-southeast-1
```

Confirm all four **Block Public Access** flags are `true`, **Versioning** is `Enabled`, and **Server-Side Encryption** is active.

#### AWS Management Console Verification
1. Open **CloudFormation → Stacks → `student-market-dev-media` → Resources / Outputs** to verify creation of the S3 media bucket, `ImageProcessor` Lambda, SQS DLQ, and CloudFront distribution.
2. Open **S3 → `<MediaBucketName>` → Permissions**: confirm **Block all public access = On** and inspect the **Bucket Policy** allowing only CloudFront `Service: cloudfront.amazonaws.com` read access scoped to `processed/*`.
3. Open **S3 → `<MediaBucketName>` → Management → Lifecycle rules**: verify `raw/` objects expire after 7 days, noncurrent versions purge after 30 days, and incomplete multipart uploads abort after 7 days.
4. Open **CloudFront → Distributions**: verify Origin Access Control (OAC) is attached to the S3 origin.

<!-- Placeholder: insert screenshots of S3 Permissions/Lifecycle and CloudFront OAC from static/images/5-Workshop/5.3-Media-pipeline/ -->
