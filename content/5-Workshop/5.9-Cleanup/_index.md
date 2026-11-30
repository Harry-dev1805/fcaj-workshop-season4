---
title: "Clean Up Resources"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

Delete resources strictly in the **reverse order of creation** to prevent CloudFormation dependency lock errors and stop ongoing hourly charges (especially from the optional `realtime` ALB/Fargate/Public IPv4 stack and AWS WAF).

---

### 1. Tear Down the Optional Realtime Stack First (If Enabled)

If you spun up `student-market-dev-realtime` for live demos, remove the entire stack immediately:

```powershell
.\Production\teardown.ps1 -Only realtime
# Or delete the CloudFormation stack directly:
aws cloudformation delete-stack --stack-name student-market-dev-realtime --profile student-market --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name student-market-dev-realtime --profile student-market --region ap-southeast-1
```

> **Important:** Simply setting `DesiredCount=0` only stops the Fargate task — the ALB and 3 Public IPv4 addresses still incur approx. $0.96/day until the `realtime` stack is deleted.

---

### 2. Delete the API Stack

```powershell
aws cloudformation delete-stack --stack-name student-market-dev --profile student-market --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name student-market-dev --profile student-market --region ap-southeast-1
```

---

### 3. Empty Versioned S3 Buckets & Delete the Media Stack

The media bucket has **Versioning** enabled, so all object versions and delete markers must be emptied before CloudFormation can delete the stack:

1. Open **AWS Management Console → S3**, select `<MediaBucketName>`, click **Empty**, type `permanently delete`, and confirm.
2. Repeat the same **Empty** step for the **CloudTrail/S3 audit log bucket** created when `EnableAuditLogging=true`.
3. Delete `student-market-dev-media` (CloudFront deletion takes several minutes because the distribution must disable first):

```powershell
aws cloudformation delete-stack --stack-name student-market-dev-media --profile student-market --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name student-market-dev-media --profile student-market --region ap-southeast-1
```

---

### 4. Delete the AWS WAF Stack (`us-east-1`)

Delete the Web ACL stack in `us-east-1` to stop prorated WAF charges:

```powershell
aws cloudformation delete-stack --stack-name student-market-dev-edge --profile student-market --region us-east-1
```

*(If you also provisioned `student-market-dev-build` or `student-market-dev-github-deploy` and no longer need CI/CD or ECR images, empty the ECR repository / artifact bucket first and delete those stacks in `ap-southeast-1`.)*

---

### 5. Delete SSM Parameters

```powershell
aws ssm get-parameters-by-path --path /student-market/dev/api --recursive --profile student-market --region ap-southeast-1 `
  --query "Parameters[].Name" --output text |
  ForEach-Object { $_ -split "\s+" } | Where-Object { $_ } |
  ForEach-Object { aws ssm delete-parameter --name $_ --profile student-market --region ap-southeast-1 }
```

---

### 6. Final Verification & Cost Guardrails

Verify zero leftover stacks or Lambda log groups remain in `ap-southeast-1`:

```powershell
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --profile student-market --region ap-southeast-1 `
  --query "StackSummaries[?starts_with(StackName,'student-market')].StackName"

aws logs describe-log-groups --log-group-name-prefix /aws/lambda/student-market --profile student-market --region ap-southeast-1 `
  --query "logGroups[].logGroupName"
```

Delete any remaining log groups and remove `aws-sam-cli-managed-default` if SAM is no longer needed. Keep your free **AWS Budget** (`AWS-FreeTier-Budget`) active. The external **Supabase** database and **Vercel** project run outside AWS and are unaffected by this cleanup.

<!-- Placeholder: insert screenshot showing clean CloudFormation stack list (0 active student-market stacks) from static/images/5-Workshop/5.9-Cleanup/ -->
