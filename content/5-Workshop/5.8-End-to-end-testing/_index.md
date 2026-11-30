---
title: "End-to-End Testing & Monitoring"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

With the core stacks (`media`, `api`, `edge`), frontend (`Vercel`), and optional `realtime` demo stack deployed, run an end-to-end verification across functional flows, security boundaries, observability, and cost tracking.

---

### 1. Functional & Edge Security E2E Verification

1. **Auth, OTP & Profile Flow:**
   - Open your deployed Vercel URL (or `localhost:3000`) and register a new student account.
   - Confirm the 6-digit OTP arrives via email (if SMTP is configured) or appears in CloudWatch Logs (`Email:LogOnly = true`), verify email via `/api/Auth/verify-email`, and log in (`POST /api/Auth/login`).
2. **Seller Request, Listing & Direct S3 Media Pipeline:**
   - Submit a seller request (`/profile`), approve it as Moderator/Admin, and create a new listing with images.
   - In browser DevTools → **Network**, confirm image uploads send a `POST` request straight to `https://<MediaBucketName>.s3.ap-southeast-1.amazonaws.com` (presigned URL — zero image bytes sent to Lambda API), then render on the listing page via `https://<CloudFrontBaseUrl>/processed/items/.../thumbnail.webp` (`HTTP 200`).
3. **Edge Security & Origin-Bypass Verification:**
   - Confirm `GET <CloudFrontBaseUrl>/api/Items/search` returns `200`.
   - Confirm `GET <ApiBaseUrl>/api/Items/search` directly against API Gateway returns `403` with `{"code":"ORIGIN_NOT_ALLOWED"}`.
   - Confirm `GET <CloudFrontBaseUrl>/api/Items/search?q=%3Cscript%3Ealert(1)%3C%2Fscript%3E` is blocked with `403` by AWS WAF.
   - Confirm `GET <CloudFrontBaseUrl>/raw/...` returns `403` (S3 `raw/` prefix is blocked from OAC).
4. **Realtime Chat (`SignalR`) & REST Fallback Verification:**
   - When `realtime` (Step 5.6) is active, open `/chat` and check DevTools → **Network → WS** for `wss://<CloudFrontBaseUrl>/hubs/chat?access_token=...` returning **`101 Switching Protocols`** and delivering live messages + order cards.
   - After tearing down `realtime`, reload `/chat` and verify messaging continues working transparently over REST API endpoints on Lambda.

---

### 2. CloudWatch Alarms & SNS Notification Check

Both `student-market-dev-media` and `student-market-dev` publish CloudWatch Alarms to the same SNS topic:

| Alarm Source | Metric / Condition Watched |
| --- | --- |
| API Lambda | Invocation errors |
| ImageProcessor Lambda | Errors, throttles, and p99 execution duration |
| SQS Failure Queue | Visible messages waiting (failed S3 image events) |

List alarms and test SNS email delivery:

```powershell
aws cloudwatch describe-alarms --profile student-market --region ap-southeast-1 `
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue}" --output table

# Temporarily force one alarm into ALARM to verify email delivery
aws cloudwatch set-alarm-state --alarm-name "<alarm name>" --state-value ALARM `
  --state-reason "workshop test" --profile student-market --region ap-southeast-1
```

> **Console Check:** Open **CloudWatch → Alarms → All alarms** to verify states return to `OK` cleanly after testing.

---

### 3. CloudWatch Logs Insights

Log groups enforce a 14-day retention (`LogRetentionDays=14`). Run a **CloudWatch → Logs Insights** query against `/aws/lambda/<ApiFunctionName>` to surface any runtime exceptions:

```text
fields @timestamp, @message
| filter @message like /error|Error|ERROR/
| sort @timestamp desc
| limit 20
```

---

### 4. CloudTrail, IAM Access Analyzer & Cost Explorer

1. **AWS CloudTrail:** Because `EnableAuditLogging=true` was set on the media stack, management events across all Regions (and S3 data events) are recorded. Open **CloudTrail → Event history** and filter `Event source = cloudformation.amazonaws.com` to audit stack deployments.
2. **IAM Access Analyzer:** Open **IAM → Access analyzer (`student-market-dev-account`)** and verify **zero** unintended external/public findings — confirm the S3 media bucket never appears as publicly accessible.
3. **AWS Cost Explorer:** Open **Billing and Cost Management → Cost Explorer**, filter `RECORD_TYPE = Usage`, **Group by = Service**, and compare daily usage against your `$10.00` AWS Budget. With `realtime` off, AWS WAF should be the only noticeable charge.

<!-- Placeholder: insert screenshots of E2E Network tab (WebP / 101 WS), CloudWatch Alarms/Logs Insights, IAM Access Analyzer (0 public findings), and Cost Explorer from static/images/5-Workshop/5.8-End-to-end-testing/ -->
