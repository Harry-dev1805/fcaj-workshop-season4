---
title: "Triển khai API Stack"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

### 1. Build và Deploy `student-market-dev`

```powershell
sam build --template-file .\aws\iac\api.yaml --build-dir .\.aws-sam\build-api

sam deploy --template-file .\.aws-sam\build-api\template.yaml `
  --stack-name student-market-dev `
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 `
  --profile student-market --region ap-southeast-1 `
  --parameter-overrides Environment=dev MediaStackName=student-market-dev-media `
    SsmParameterPath=/student-market/dev/api SkipDatabaseSeed=true EnforceOriginVerify=false `
    "FrontendOrigins=http://localhost:3000"
```

#### Giải thích các tham số

| Tham số | Giá trị | Ý nghĩa |
| --- | --- | --- |
| `MediaStackName` | `student-market-dev-media` | Import tên bucket, URL CloudFront và SNS topic qua `Fn::ImportValue`. |
| `SsmParameterPath` | `/student-market/dev/api` | Truyền vào `SSM_CONFIG_PATH` để đọc khi cold start. |
| `SkipDatabaseSeed` | `true` | Migration đã chạy sẵn qua session pooler ở bước 5.2, giúp giảm thời gian cold start của Lambda. |
| `EnforceOriginVerify` | `false` | Sẽ bật thành `true` ở **Mục 5.5** sau khi gắn header trên CloudFront. |
| `SubnetIds`, `SecurityGroupIds` | Để trống | Giữ Lambda chạy ngoài VPC để không cần NAT Gateway. |
| `GoogleClientId`, `EmailUsername` | Tùy chọn | Bật Google Sign-In và gửi OTP qua Gmail SMTP. Nếu bỏ trống `EmailUsername`, mã OTP được ghi ra CloudWatch Logs. |

---

### 2. Rà soát IAM Role theo nguyên tắc ít quyền nhất

Mở **AWS Management Console → IAM → Roles**, tìm Execution Role của hàm Lambda API do stack `student-market-dev` tạo và xác nhận policy chỉ cấp đúng quyền:
- `ssm:GetParametersByPath` trên `/student-market/dev/api*` và `kms:Decrypt` chỉ thông qua dịch vụ `ssm.ap-southeast-1.amazonaws.com`.
- Các quyền S3 cần thiết trên `<MediaBucketName>` để tạo presigned POST và kiểm tra object tồn tại (`HeadObject`).
- Ghi log vào đúng CloudWatch Log Group của chính hàm Lambda đó.

Đảm bảo **không** đính kèm bất kỳ AWS Managed Policy dạng `*FullAccess` nào.

---

### 3. Ghi lại Output của Stack

```powershell
aws cloudformation describe-stacks --stack-name student-market-dev `
  --profile student-market --region ap-southeast-1 --query "Stacks[0].Outputs" --output table
```

Lưu lại **`ApiBaseUrl`** và **`ApiOriginDomain`** để kiểm thử ở **Mục 5.4.3** và gắn vào CloudFront ở **Mục 5.5**.

<!-- Placeholder: chèn ảnh chụp API Gateway HTTP API, cấu hình Lambda và IAM Role tại static/images/5-Workshop/5.4-Serverless-api/ -->
