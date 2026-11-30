---
title: "Chuẩn bị (Prerequisites)"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Công cụ cần cài đặt

Cài đặt các công cụ sau trên máy cá nhân (toàn bộ lệnh mẫu trong workshop sử dụng **Windows PowerShell**):

| Công cụ | Mục đích | Lệnh kiểm tra |
| --- | --- | --- |
| **AWS CLI v2** | Gọi API AWS và quản lý CloudFormation/SSM | `aws --version` |
| **AWS SAM CLI** | Validate, build và deploy các template Serverless | `sam --version` |
| **.NET 8 SDK** | Biên dịch API & Lambda ImageProcessor, chạy EF Core migration | `dotnet --version` |
| **Docker** *(tùy chọn)* | Cần khi test LocalStack hoặc build image cho ECS Fargate (Mục 5.6) | `docker --version` |
| **Git** | Tải mã nguồn `student-flea-market-be` và `student-flea-market-fe` | `git --version` |
| **curl** | Kiểm thử mã HTTP qua CloudFront, WAF và API Gateway | `curl.exe --version` |

---

### 2. Tài khoản AWS, IAM User & Cảnh báo ngân sách

1. **Tạo IAM User riêng (không dùng Root user):**
   - Truy cập **AWS Management Console → IAM → Users → Create user** (ví dụ: `student-market`).
   - Cấp quyền cần thiết cho CloudFormation, S3, Lambda, API Gateway, IAM Roles, SQS, SNS, CloudWatch, CloudFront, WAF, SSM, KMS (qua SSM), CloudTrail, IAM Access Analyzer (và ECS/EC2/ECR/CodeBuild nếu triển khai thêm Mục 5.6).
   - Tạo **Access key** trong mục **Security credentials** để cấu hình CLI.

2. **Cấu hình Profile trên AWS CLI (`ap-southeast-1`):**

```powershell
aws configure --profile student-market
# Default region name: ap-southeast-1
# Default output format: json

aws sts get-caller-identity --profile student-market
```

3. **Tạo AWS Budget trước khi triển khai tài nguyên:**
   - Mở **AWS Management Console → Billing and Cost Management → Budgets → Create budget**.
   - Chọn **Customize (advanced) → Cost budget**, đặt ngưỡng **$10,00/tháng** (ví dụ tên `AWS-FreeTier-Budget`) và nhập email nhận cảnh báo khi vượt 50% / 80% ngân sách dự kiến hoặc thực tế.

<!-- Placeholder: chèn ảnh chụp màn hình IAM User và AWS Budget tại static/images/5-Workshop/5.2-Prerequisites/ -->

---

### 3. Cơ sở dữ liệu Supabase PostgreSQL & Migration

1. Tạo một project **Supabase** gói Free ở khu vực **Singapore (`ap-southeast-1`)**.
2. Lấy **hai** chuỗi kết nối trong **Project Settings → Database → Connection string**:
   - **Session Pooler:** Dùng để chạy EF Core migration từ máy cá nhân.
   - **Transaction Pooler (cổng 6543)** kèm `No Reset On Close=true`: Lưu lại để đưa vào SSM Parameter Store ở Mục 5.4 (vì Lambda chạy ngoài VPC còn địa chỉ kết nối trực tiếp của Supabase chỉ hỗ trợ IPv6).

3. Chạy EF Core migration từ máy cá nhân trước khi deploy API stack:

```powershell
cd student-flea-market-be
$env:ConnectionStrings__DefaultConnection = "<chuoi-ket-noi-session-pooler>"
dotnet ef database update --project .\StudentFleaMarket.Infrastructure --startup-project .\StudentFleaMarket.API
```

---

### 4. Kiểm tra mã nguồn & SAM Template

Mở terminal tại thư mục gốc chứa mã nguồn triển khai của **Student Flea Market** và kiểm tra cú pháp các template:

```powershell
sam validate --lint --template-file .\aws\iac\media-pipeline.yaml
sam validate --lint --template-file .\aws\iac\api.yaml
```

Mọi lệnh triển khai ở các bước tiếp theo đều thực hiện từ thư mục gốc này.
