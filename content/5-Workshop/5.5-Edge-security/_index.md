---
title: "Edge Security (WAF & CloudFront)"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Up to Step 5.4, clients could call the API Gateway endpoint directly. In this step, **Amazon CloudFront** becomes the sole public entry point: **AWS WAF** inspects requests at the edge, CloudFront forwards `/api/*` to API Gateway with the shared `X-Origin-Verify` header, and `OriginVerifyMiddleware` (`StudentFleaMarket.API/Middleware/OriginVerifyMiddleware.cs`) rejects any direct origin call missing that secret using constant-time comparison (`CryptographicOperations.FixedTimeEquals`).

---

### 1. Deploy the AWS WAF Web ACL (`us-east-1`)

AWS WAF Web ACLs attached to CloudFront (`scope: CLOUDFRONT`) **must** be deployed in **`us-east-1`**:

```powershell
aws cloudformation deploy --template-file .\aws\iac\edge-waf.yaml `
  --stack-name student-market-dev-edge --profile student-market --region us-east-1 `
  --parameter-overrides Environment=dev SubscribeFreePlan=false IncludeSqliRule=false ApiRateLimitPer5Min=500

$webAcl = (aws cloudformation describe-stacks --stack-name student-market-dev-edge --profile student-market --region us-east-1 `
  --query "Stacks[0].Outputs[?OutputKey=='WebAclArn'].OutputValue" --output text)
```

The Web ACL configures **4 rules**: per-IP rate limiting (500 requests / 5 minutes on `/api/*`), Amazon IP Reputation List, Common Rule Set, and Known Bad Inputs. Setting `SubscribeFreePlan=false` keeps usage-based WAF pricing (approx. $9.00/month prorated hourly).

> **Console Check:** Switch your AWS Management Console region to **US East (N. Virginia) / Global (CloudFront)** and open **WAF & Shield → Web ACLs** to inspect the 4 rules and sample blocked requests later.

---

### 2. Attach WAF & Origin Routing to CloudFront

Redeploy `student-market-dev-media` passing `$webAcl`, `<ApiOriginDomain>` (from Step 5.4.2), and `$originSecret` (kept from Step 5.4.1):

```powershell
$apiDomain = "<ApiOriginDomain>"
sam deploy --template-file .\.aws-sam\build-media-pipeline\template.yaml `
  --stack-name student-market-dev-media `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev EnableAuditLogging=true AlertEmail=<alert-email> "FrontendOrigins=http://localhost:3000" `
    WebAclArn=$webAcl ApiOriginDomain=$apiDomain OriginVerifySecret=$originSecret
```

---

### 3. Enforce `X-Origin-Verify` on the Backend API

Redeploy `student-market-dev` with `EnforceOriginVerify=true`. Requests to `/api/*` without the exact header now return HTTP `403` (`ORIGIN_NOT_ALLOWED`), while `/health` remains accessible for health checks:

```powershell
sam deploy --template-file .\.aws-sam\build-api\template.yaml `
  --stack-name student-market-dev `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev MediaStackName=student-market-dev-media `
    SsmParameterPath=/student-market/dev/api SkipDatabaseSeed=true EnforceOriginVerify=true `
    "FrontendOrigins=http://localhost:3000"
```

---

### 4. Verify WAF & Origin Isolation

```powershell
$cdn = "<CloudFrontBaseUrl>"; $api = "<ApiBaseUrl>"

# Expect 200 — traffic enters cleanly via CloudFront + WAF
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/api/Items/search"

# Expect 403 {"code":"ORIGIN_NOT_ALLOWED"} — direct API Gateway bypass blocked
curl.exe -s "$api/api/Items/search"

# Expect 403 — XSS payload blocked by AWS WAF CommonRuleSet at the edge
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/api/Items/search?q=%3Cscript%3Ealert(1)%3C%2Fscript%3E"
```

Finally, update `NEXT_PUBLIC_API_URL=<CloudFrontBaseUrl>/api` for the frontend, and once your Vercel HTTPS domain is active (Step 5.7), redeploy **both** `student-market-dev-media` and `student-market-dev` with `FrontendOrigins=<your-vercel-url>`.

<!-- Placeholder: insert screenshots of AWS WAF Web ACL (us-east-1), CloudFront Origins/Behaviors, and 403 block verification from static/images/5-Workshop/5.5-Edge-security/ -->
