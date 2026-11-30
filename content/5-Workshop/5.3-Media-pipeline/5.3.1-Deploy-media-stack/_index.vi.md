---
title: "Triển khai Media Stack"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

### 1. Build và Deploy bằng AWS SAM

```powershell
sam build --template-file .\aws\iac\media-pipeline.yaml --build-dir .\.aws-sam\build-media-pipeline

sam deploy --template-file .\.aws-sam\build-media-pipeline\template.yaml `
  --stack-name student-market-dev-media `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 `
  --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev EnableAuditLogging=true AlertEmail=<email-nhan-canh-bao> `
    "FrontendOrigins=http://localhost:3000"
```

#### Tham số chính của Stack

| Tham số | Giá trị ở bước này | Ý nghĩa |
| --- | --- | --- |
| `FrontendOrigins` | `http://localhost:3000` | Domain được phép POST thẳng lên S3 (CORS). Sẽ cập nhật sang domain Vercel ở bước 5.5/5.7. |
| `AlertEmail` | `<email-nhan-canh-bao>` | Email nhận thư xác nhận SNS và các cảnh báo từ CloudWatch. |
| `EnableAuditLogging` | `true` | Tạo CloudTrail (management + S3 data events) và S3 bucket riêng lưu log audit. |
| `RawRetentionDays` | `7` (mặc định) | Số ngày giữ file gốc trong `raw/` sau khi đã nén WebP. |
| `WebAclArn`, `ApiOriginDomain`, `OriginVerifySecret` | Để trống | Sẽ gắn ở **Mục 5.5 (Bảo mật Edge)**. |

> **Lưu ý:** CloudFront mất vài phút để khởi tạo. Sau khi deploy xong, hãy mở hộp thư `<email-nhan-canh-bao>` và bấm **Confirm subscription** trong email của AWS Notifications để kích hoạt nhận cảnh báo.

---

### 2. Đọc Output của Stack

```powershell
aws cloudformation describe-stacks --stack-name student-market-dev-media `
  --profile student-market --region ap-southeast-1 --query "Stacks[0].Outputs" --output table
```

Ghi lại các giá trị quan trọng sau để dùng cho các bước kế tiếp:
- `MediaBucketName`
- `CloudFrontBaseUrl`
- `CloudFrontDistributionArn`
- `AlertTopicArn`

---

### 3. Kiểm tra cấu hình bảo mật (CLI & AWS Console)

#### Kiểm tra nhanh bằng CLI
```powershell
$bucket = "<MediaBucketName>"
aws s3api get-public-access-block --bucket $bucket --profile student-market --region ap-southeast-1
aws s3api get-bucket-versioning --bucket $bucket --profile student-market --region ap-southeast-1
aws s3api get-bucket-encryption --bucket $bucket --profile student-market --region ap-southeast-1
```

Đảm bảo cả bốn cờ **Block Public Access** đều là `true`, **Versioning** ở trạng thái `Enabled` và bucket đã bật mã hóa mặc định.

#### Đối chiếu trên AWS Management Console
1. Mở **CloudFormation → Stacks → `student-market-dev-media` → Resources / Outputs** để xác nhận toàn bộ tài nguyên đã `CREATE_COMPLETE`.
2. Mở **S3 → `<MediaBucketName>` → Permissions**: xác nhận **Block all public access = On** và kiểm tra **Bucket Policy** chỉ cho phép `cloudfront.amazonaws.com` đọc trong phạm vi `processed/*`.
3. Mở **S3 → `<MediaBucketName>` → Management → Lifecycle rules**: kiểm tra rule xóa `raw/` sau 7 ngày, xóa version cũ sau 30 ngày và hủy multipart upload sau 7 ngày.
4. Mở **CloudFront → Distributions**: kiểm tra cấu hình Origin Access Control (OAC) trỏ về bucket S3.

<!-- Placeholder: chèn ảnh chụp S3 Permissions/Lifecycle và CloudFront OAC tại static/images/5-Workshop/5.3-Media-pipeline/ -->
