---
title: "Test the image pipeline"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

In production, the browser uploads using a presigned POST policy issued by the backend API. Before deploying the API, simulate an upload directly via the AWS CLI using the exact same object key pattern: `raw/users/{userId}/items/{itemId}/{uploadId}.{ext}`.

### 1. Upload a Test Image to `raw/`

```powershell
$bucket   = "<MediaBucketName>"
$cdn      = "<CloudFrontBaseUrl>"
$userId   = [guid]::NewGuid(); $itemId = [guid]::NewGuid(); $uploadId = [guid]::NewGuid()

aws s3 cp .\test.jpg "s3://$bucket/raw/users/$userId/items/$itemId/$uploadId.jpg" `
  --content-type image/jpeg --profile student-market --region ap-southeast-1
```

### 2. Verify Processed WebP Outputs & OAC Boundaries

Wait a few seconds for `ImageProcessor` (`LARGE_MAX_WIDTH=1600`, `THUMBNAIL_MAX_WIDTH=480`, `WEBP_QUALITY=82`) to finish, then check `processed/`:

```powershell
aws s3 ls "s3://$bucket/processed/items/$itemId/$uploadId/" --profile student-market --region ap-southeast-1
```

Expected files: `large.webp` and `thumbnail.webp`. Next, verify that CloudFront serves `processed/*` while denying `raw/*`:

```powershell
# Expect 200 - processed WebP delivered via CloudFront OAC
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/processed/items/$itemId/$uploadId/thumbnail.webp"

# Expect 403 - raw/ objects are strictly blocked from CloudFront access
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/raw/users/$userId/items/$itemId/$uploadId.jpg"
```

### 3. Inspect Lambda Logs & Test the SQS Dead-Letter Queue

Check recent `ImageProcessor` logs:

```powershell
$fn = (aws cloudformation describe-stacks --stack-name student-market-dev-media --profile student-market --region ap-southeast-1 `
  --query "Stacks[0].Outputs[?OutputKey=='ImageProcessorFunctionName'].OutputValue" --output text)
aws logs tail "/aws/lambda/$fn" --since 10m --profile student-market --region ap-southeast-1
```

To verify failure handling, rename a plain text file to `.jpg` and upload it under `raw/users/$userId/items/$itemId/...`:
1. `ImageProcessor` rejects the invalid image payload (`MAX_SOURCE_BYTES = 10 MB`, strict Magic/Magick format validation).
2. After AWS Lambda's asynchronous retries fail, verify in **AWS Management Console → Amazon SQS → Queues** that the failed event lands in the DLQ and triggers the CloudWatch DLQ alarm email via SNS.

<!-- Placeholder: insert screenshots of S3 processed WebP objects, SQS DLQ message, and CloudWatch log output from static/images/5-Workshop/5.3-Media-pipeline/ -->
