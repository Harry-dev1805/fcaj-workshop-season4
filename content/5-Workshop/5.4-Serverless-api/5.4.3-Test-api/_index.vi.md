---
title: "Kiểm thử API"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

### 1. Chạy Smoke Test trực tiếp tới API Gateway

Kiểm tra endpoint `/health`, các endpoint public đọc dữ liệu từ Supabase PostgreSQL và cơ chế chặn thiếu JWT trước khi bật lớp bảo vệ CloudFront/WAF:

```powershell
$api = "<ApiBaseUrl>"

# Health check — kỳ vọng {"status":"ok"}
curl.exe -s "$api/health"

# Endpoint danh mục & tìm kiếm — kỳ vọng HTTP 200 trả về JSON từ Supabase
curl.exe -s "$api/api/Items/categories"
curl.exe -s "$api/api/Items/search"

# Endpoint bảo vệ không kèm JWT — kỳ vọng HTTP 401
curl.exe -s -o NUL -w "%{http_code}`n" -X POST "$api/api/Items/sell/00000000-0000-0000-0000-000000000000/images/presign"
```

---

### 2. Kiểm tra Cold Start & Xác nhận Log không lộ Secret

Request đầu tiên sau khi deploy sẽ có độ trễ cold start để Lambda khởi động runtime .NET 8 và nạp secret từ SSM Parameter Store:

```powershell
$fn = (aws cloudformation describe-stacks --stack-name student-market-dev --profile student-market --region ap-southeast-1 `
  --query "Stacks[0].Outputs[?OutputKey=='ApiFunctionName'].OutputValue" --output text)
aws logs tail "/aws/lambda/$fn" --since 10m --profile student-market --region ap-southeast-1
```

Xác nhận log **không** ghi mật khẩu database, khóa JWT hay toàn bộ secret `X-Origin-Verify`. Có thể xem trực quan trong **AWS Management Console → CloudWatch → Log groups → `/aws/lambda/<ApiFunctionName>`**.

---

### 3. Kết nối thử từ Frontend cục bộ (`localhost:3000`)

Tạm thời trỏ `student-flea-market-fe/.env.local` với `NEXT_PUBLIC_API_URL=<ApiBaseUrl>/api`, chạy `npm run dev`, thử đăng ký tài khoản, tạo tin đăng và tải ảnh lên để xác nhận vòng khép kín:
`API cấp presign → Trình duyệt POST thẳng S3 raw/ → Lambda ImageProcessor tạo WebP → Xác nhận tin đăng → CloudFront hiển thị thumbnail.webp`.

<!-- Placeholder: chèn ảnh chụp kết quả kiểm thử API & giao diện Frontend kết nối API tại static/images/5-Workshop/5.4-Serverless-api/ -->
