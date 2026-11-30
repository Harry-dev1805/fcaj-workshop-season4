---
title: "Dọn dẹp tài nguyên"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

Xóa tài nguyên theo đúng **thứ tự ngược với lúc khởi tạo** để tránh lỗi ràng buộc phụ thuộc (`Fn::ImportValue` / versioned S3) và chấm dứt toàn bộ chi phí phát sinh theo giờ (đặc biệt từ stack `realtime` tùy chọn và AWS WAF).

---

### 1. Gỡ bỏ Stack Realtime tùy chọn trước tiên (nếu đang bật)

Nếu bạn đã bật `student-market-dev-realtime` để trình diễn, hãy xóa toàn bộ stack ngay sau buổi demo:

```powershell
.\Production\teardown.ps1 -Only realtime
# Hoặc xóa trực tiếp stack CloudFormation:
aws cloudformation delete-stack --stack-name student-market-dev-realtime --profile student-market --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name student-market-dev-realtime --profile student-market --region ap-southeast-1
```

> **Lưu ý quan trọng:** Chỉ chỉnh `DesiredCount=0` mới chỉ dừng task Fargate — ALB và 3 địa chỉ IPv4 công khai vẫn bị tính khoảng $0,96/ngày nếu chưa xóa hẳn stack `realtime`.

---

### 2. Xóa Stack API

```powershell
aws cloudformation delete-stack --stack-name student-market-dev --profile student-market --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name student-market-dev --profile student-market --region ap-southeast-1
```

---

### 3. Làm rỗng S3 Bucket có Versioning & Xóa Media Stack

Media bucket có bật **Versioning**, vì vậy bắt buộc phải xóa sạch mọi phiên bản object trước khi xóa stack:

1. Mở **AWS Management Console → S3**, chọn `<MediaBucketName>`, bấm **Empty**, nhập `permanently delete` và xác nhận.
2. Làm tương tự thao tác **Empty** cho **bucket log CloudTrail/audit** (nếu đã bật `EnableAuditLogging=true`).
3. Xóa `student-market-dev-media` (CloudFront mất vài phút để disable trước khi xóa hẳn):

```powershell
aws cloudformation delete-stack --stack-name student-market-dev-media --profile student-market --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name student-market-dev-media --profile student-market --region ap-southeast-1
```

---

### 4. Xóa Stack AWS WAF (`us-east-1`)

Xóa Web ACL tại `us-east-1` để dừng tính phí WAF:

```powershell
aws cloudformation delete-stack --stack-name student-market-dev-edge --profile student-market --region us-east-1
```

*(Nếu trước đó có triển khai `student-market-dev-build` hoặc `student-market-dev-github-deploy` và không còn sử dụng, hãy làm rỗng ECR repository / S3 artifact bucket rồi xóa hai stack này tại `ap-southeast-1`.)*

---

### 5. Xóa các tham số trong SSM Parameter Store

```powershell
aws ssm get-parameters-by-path --path /student-market/dev/api --recursive --profile student-market --region ap-southeast-1 `
  --query "Parameters[].Name" --output text |
  ForEach-Object { $_ -split "\s+" } | Where-Object { $_ } |
  ForEach-Object { aws ssm delete-parameter --name $_ --profile student-market --region ap-southeast-1 }
```

---

### 6. Kiểm tra lần cuối & Giữ lại Cảnh báo Ngân sách

Đảm bảo không còn stack hay Log Group dư thừa tại `ap-southeast-1`:

```powershell
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --profile student-market --region ap-southeast-1 `
  --query "StackSummaries[?starts_with(StackName,'student-market')].StackName"

aws logs describe-log-groups --log-group-name-prefix /aws/lambda/student-market --profile student-market --region ap-southeast-1 `
  --query "logGroups[].logGroupName"
```

Xóa các Log Group còn sót và gỡ stack `aws-sam-cli-managed-default` nếu không còn dùng SAM. Giữ nguyên **AWS Budget** (`AWS-FreeTier-Budget`, miễn phí). Cơ sở dữ liệu **Supabase** và project **Vercel** nằm ngoài AWS nên không bị ảnh hưởng bởi quá trình dọn dẹp này.

<!-- Placeholder: chèn ảnh chụp danh sách CloudFormation sau khi dọn sạch stack tại static/images/5-Workshop/5.9-Cleanup/ -->
