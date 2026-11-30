---
title: "Media Pipeline & Storage"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

The **Media Stack** (`student-market-dev-media`) is deployed first because the API stack imports its CloudFormation exports (`MediaBucketName`, `CloudFrontUrl`, `AlertTopicArn`).

### How the Media Pipeline Works

1. **Presigned Policy Generation:** The API verifies the authenticated seller, MIME type (`JPEG`/`PNG`/`WebP`), image count (max 8 per listing), and max size (10 MB), then issues a 10-minute **presigned S3 POST policy** locked to `raw/users/{userId}/items/{itemId}/{uploadId}.{ext}`.
2. **Direct Browser Upload:** The client POSTs directly to the private Amazon S3 bucket — binary image bytes never pass through API Gateway or Lambda API.
3. **Event-Driven Conversion:** `s3:ObjectCreated` under `raw/` invokes **`StudentFleaMarket.ImageProcessor` Lambda** (using Magick.NET), producing `large.webp` (1600px max width) and `thumbnail.webp` (480px max width, WebP quality 82) under `processed/`.
4. **Scoped Edge Delivery & Lifecycle:** **Amazon CloudFront** reads *only* `processed/*` through **Origin Access Control (OAC)** (`PriceClass_200`), while `raw/` stays strictly private and auto-expires after 7 days (`RawRetentionDays=7`).
5. **Failure Isolation:** After two failed retries (for example, corrupt or oversized uploads exceeding 10 MB / 40M pixels), the event routes to an encrypted **Amazon SQS** failure queue and triggers a CloudWatch Alarm → SNS email.

### Steps in This Module

1. [Deploy the media stack](5.3.1-deploy-media-stack/)
2. [Test the image pipeline](5.3.2-test-pipeline/)
