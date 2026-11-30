---
title: "Bảo mật Edge với AWS WAF"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Đến Mục 5.4, người dùng vẫn có thể gọi thẳng URL của API Gateway. Ở bước này, **Amazon CloudFront** trở thành cổng công khai duy nhất: **AWS WAF** lọc request ở tầng edge, CloudFront chuyển `/api/*` vào API Gateway kèm header bí mật `X-Origin-Verify`, và `OriginVerifyMiddleware` (`StudentFleaMarket.API/Middleware/OriginVerifyMiddleware.cs`) so sánh bằng thuật toán thời gian hằng (`CryptographicOperations.FixedTimeEquals`) để chặn mọi lượt gọi trực tiếp không qua CloudFront.

---

### 1. Tạo AWS WAF Web ACL (`us-east-1`)

AWS WAF gắn vào CloudFront (`scope: CLOUDFRONT`) **bắt buộc** phải triển khai tại region **`us-east-1`**:

```powershell
aws cloudformation deploy --template-file .\aws\iac\edge-waf.yaml `
  --stack-name student-market-dev-edge --profile student-market --region us-east-1 `
  --parameter-overrides Environment=dev SubscribeFreePlan=false IncludeSqliRule=false ApiRateLimitPer5Min=500

$webAcl = (aws cloudformation describe-stacks --stack-name student-market-dev-edge --profile student-market --region us-east-1 `
  --query "Stacks[0].Outputs[?OutputKey=='WebAclArn'].OutputValue" --output text)
```

Web ACL gồm **4 bộ quy tắc**: giới hạn tần suất theo IP (500 request / 5 phút cho `/api/*`), Amazon IP Reputation List, Common Rule Set và Known Bad Inputs. Tham số `SubscribeFreePlan=false` giữ cơ chế tính phí theo nhu cầu (khoảng $9,00/tháng, tính theo giờ sử dụng).

> **Kiểm tra trên Console:** Chuyển vùng trên AWS Console sang **US East (N. Virginia) / Global (CloudFront)** rồi mở **WAF & Shield → Web ACLs** để xem 4 rule và thống kê các request bị chặn.

---

### 2. Gắn WAF & Định tuyến `/api/*` qua CloudFront

Deploy lại `student-market-dev-media` kèm `$webAcl`, `<ApiOriginDomain>` (lấy ở Mục 5.4.2) và `$originSecret` (đã giữ từ Mục 5.4.1):

```powershell
$apiDomain = "<ApiOriginDomain>"
sam deploy --template-file .\.aws-sam\build-media-pipeline\template.yaml `
  --stack-name student-market-dev-media `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev EnableAuditLogging=true AlertEmail=<email-nhan-canh-bao> "FrontendOrigins=http://localhost:3000" `
    WebAclArn=$webAcl ApiOriginDomain=$apiDomain OriginVerifySecret=$originSecret
```

---

### 3. Bật kiểm tra `X-Origin-Verify` trên Backend API

Deploy lại `student-market-dev` với `EnforceOriginVerify=true`. Mọi request vào `/api/*` không có header hợp lệ sẽ nhận HTTP `403` (`ORIGIN_NOT_ALLOWED`), riêng `/health` vẫn mở để phục vụ kiểm tra trạng thái:

```powershell
sam deploy --template-file .\.aws-sam\build-api\template.yaml `
  --stack-name student-market-dev `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev MediaStackName=student-market-dev-media `
    SsmParameterPath=/student-market/dev/api SkipDatabaseSeed=true EnforceOriginVerify=true `
    "FrontendOrigins=http://localhost:3000"
```

---

### 4. Kiểm chứng WAF & Khả năng chặn gọi tắt Origin

```powershell
$cdn = "<CloudFrontBaseUrl>"; $api = "<ApiBaseUrl>"

# Kỳ vọng 200 — đi đúng qua CloudFront + WAF
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/api/Items/search"

# Kỳ vọng 403 {"code":"ORIGIN_NOT_ALLOWED"} — bị chặn khi gọi thẳng API Gateway
curl.exe -s "$api/api/Items/search"

# Kỳ vọng 403 — payload XSS bị AWS WAF chặn ngay tại edge
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/api/Items/search?q=%3Cscript%3Ealert(1)%3C%2Fscript%3E"
```

Cuối cùng, trỏ frontend sang CloudFront (`NEXT_PUBLIC_API_URL=<CloudFrontBaseUrl>/api`), và khi có domain HTTPS chính thức trên Vercel (Mục 5.7), deploy lại **cả hai** stack với `FrontendOrigins=<domain-vercel>`.

<!-- Placeholder: chèn ảnh chụp AWS WAF Web ACL (us-east-1), CloudFront Behaviors và kết quả chặn 403 tại static/images/5-Workshop/5.5-Edge-security/ -->
