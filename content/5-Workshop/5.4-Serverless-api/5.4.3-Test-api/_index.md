---
title: "Test the API"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

### 1. Run Smoke Tests Against API Gateway

Verify health checks, public read endpoints against Supabase PostgreSQL, and authentication enforcement before enabling Edge protection:

```powershell
$api = "<ApiBaseUrl>"

# Health check — expect {"status":"ok"}
curl.exe -s "$api/health"

# Public catalog endpoints — expect HTTP 200 JSON from Supabase
curl.exe -s "$api/api/Items/categories"
curl.exe -s "$api/api/Items/search"

# Protected presign endpoint without JWT — expect HTTP 401
curl.exe -s -o NUL -w "%{http_code}`n" -X POST "$api/api/Items/sell/00000000-0000-0000-0000-000000000000/images/presign"
```

---

### 2. Inspect Cold Start & Verify Zero Secret Leaks in Logs

The first invocation triggers a cold start as Lambda boots the .NET 8 runtime and reads secrets from SSM Parameter Store:

```powershell
$fn = (aws cloudformation describe-stacks --stack-name student-market-dev --profile student-market --region ap-southeast-1 `
  --query "Stacks[0].Outputs[?OutputKey=='ApiFunctionName'].OutputValue" --output text)
aws logs tail "/aws/lambda/$fn" --since 10m --profile student-market --region ap-southeast-1
```

Confirm the logs contain **no** database passwords, JWT signing keys, or raw presigned credentials. You can also inspect the same invocations in **AWS Management Console → CloudWatch → Log groups → `/aws/lambda/<ApiFunctionName>`**.

---

### 3. Smoke-Test with Local Frontend (`localhost:3000`)

Configure `student-flea-market-fe/.env.local` temporarily with `NEXT_PUBLIC_API_URL=<ApiBaseUrl>/api`, start `npm run dev`, register an account, create a test listing, and upload an image. Verify the full loop:
`API presign → Browser direct POST to S3 raw/ → ImageProcessor WebP → Confirm listing → CloudFront serves thumbnail.webp`.

<!-- Placeholder: insert screenshot of curl test output & local frontend connected to AWS API from static/images/5-Workshop/5.4-Serverless-api/ -->
