---
title: "Tổng quan & Kiến trúc"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Sơ đồ kiến trúc hệ thống

**Student Flea Market** tách bạch các stack serverless cốt lõi chạy thường trực (`media`, `api`, `edge`) khỏi các stack phục vụ trình diễn tùy chọn (`realtime`, `build`), giữ chi phí khi nhàn rỗi ở mức tối thiểu mà vẫn đảm bảo bảo mật và giám sát chuẩn doanh nghiệp.

![Sơ đồ kiến trúc Student Flea Market](/images/2-Proposal/architecture-clean.png)

<!-- Placeholder: chèn thêm sơ đồ workshop chi tiết nếu upload vào static/images/5-Workshop/ -->

#### Luồng dữ liệu & xử lý chính

1. **Luồng tải ảnh trực tiếp & chuyển đổi WebP:**
   - Người bán đã xác thực gửi yêu cầu cấp quyền upload qua `POST /api/Items/sell/{id}/images/presign`.
   - Lambda API kiểm tra quyền sở hữu tin đăng, định dạng MIME (`JPEG`/`PNG`/`WebP`), số lượng ảnh tối đa (8 ảnh/tin) và dung lượng tối đa (10 MB), sau đó trả về **presigned S3 POST policy** có hạn 10 phút gắn chặt vào khóa `raw/users/{userId}/items/{itemId}/{uploadId}.{ext}`.
   - Trình duyệt đẩy file thẳng lên S3 bucket riêng tư (`raw/`) mà không đi qua API Gateway hay Lambda API.
   - Sự kiện `s3:ObjectCreated` kích hoạt **Lambda `ImageProcessor`** để tạo bản `large.webp` (chiều rộng tối đa 1600px) và `thumbnail.webp` (480px, chất lượng 82) tại `processed/`; ảnh gốc ở `raw/` tự động xóa sau `7 ngày`. Nếu lỗi sau 2 lần retry, sự kiện được chuyển vào **SQS DLQ** được mã hóa.
2. **Luồng gọi API được bảo vệ:**
   - Người dùng truy cập giao diện tĩnh Next.js trên **Vercel** và gọi API thông qua **CloudFront**.
   - **AWS WAF** (`us-east-1`) áp dụng giới hạn tần suất (500 req / 5 phút / IP) và các bộ rule quản lý trước khi CloudFront chuyển `/api/*` tới **API Gateway HTTP API** kèm header bí mật `X-Origin-Verify`.
   - `OriginVerifyMiddleware` chặn mọi request gọi thẳng vào URL API Gateway thiếu header hợp lệ (`403 ORIGIN_NOT_ALLOWED`), còn `Lambda API` xác thực JWT và truy vấn **Supabase PostgreSQL** qua transaction pooler (`cổng 6543`).
3. **Luồng Chat Realtime tùy chọn:**
   - Khi bật stack `realtime.yaml` để demo, kết nối WebSocket `/hubs/chat?access_token=<jwt>` đi qua CloudFront và **ALB** vào task **ECS Fargate ARM64** chạy SignalR `ChatHub`. Khi tắt stack này, chat tự động chuyển về dùng REST trên Lambda.

---

### 2. Tổng quan các Stack CloudFormation / SAM

| Stack | Template | Region | Tài nguyên chính | Phạm vi Workshop |
| --- | --- | --- | --- | --- |
| `student-market-dev-media` | `media-pipeline.yaml` | `ap-southeast-1` | S3 bucket riêng tư, Lambda `ImageProcessor`, SQS DLQ, CloudFront + OAC, SNS, CloudWatch Alarm, CloudTrail, IAM Access Analyzer | Cốt lõi (Mục 5.3) |
| `student-market-dev` | `api.yaml` | `ap-southeast-1` | Lambda API (1.024 MB, 30s), API Gateway HTTP API, Log Group, Alarm | Cốt lõi (Mục 5.4) |
| `student-market-dev-edge` | `edge-waf.yaml` | **`us-east-1`** | AWS WAF Web ACL (scope `CLOUDFRONT`, 4 quy tắc) | Cốt lõi (Mục 5.5) |
| `student-market-dev-realtime` | `realtime.yaml` | `ap-southeast-1` | ALB + ECS Fargate ARM64 (0,25 vCPU / 0,5 GB) cho SignalR | Tùy chọn Demo (Mục 5.6) |
| `student-market-dev-build` | `build.yaml` | `ap-southeast-1` | Amazon ECR + AWS CodeBuild ARM64 | Tùy chọn Demo (Mục 5.6) |
| `student-market-dev-github-deploy` | `github-deploy.yaml` | `ap-southeast-1` | IAM Role cho GitHub Actions OIDC + bucket artifact SAM | Tự động hóa (Mục 5.7) |

---

### 3. Tổng hợp Tech Stack

| Tầng | Công nghệ / Dịch vụ |
| --- | --- |
| **Frontend** | Next.js 16 (Static Export), React 19, TypeScript, Tailwind CSS 4, shadcn/ui, TanStack Query, Zustand, React Hook Form + Zod — host trên **Vercel Hobby** |
| **Backend** | ASP.NET Core 8 (Clean Architecture: API, Application, Domain, Infrastructure), EF Core 8, Npgsql, FluentValidation, Mapster, Serilog, SignalR |
| **Xử lý ảnh** | AWS Lambda .NET 8 (`StudentFleaMarket.ImageProcessor`) sử dụng Magick.NET |
| **Cơ sở dữ liệu** | PostgreSQL trên **Supabase (Singapore)** — Session Pooler cho EF migration, Transaction Pooler (`cổng 6543`) cho Lambda |
| **AWS Core & Bảo mật** | S3, CloudFront (OAC, `PriceClass_200`), AWS WAF, API Gateway HTTP API, SSM Parameter Store (`SecureString` + KMS `aws/ssm`), IAM, IAM Access Analyzer, CloudTrail |
| **Giám sát & Chi phí** | CloudWatch Logs/Alarms, SQS DLQ, SNS Email Alerts, AWS Budgets, Cost Explorer |
| **IaC & CI/CD** | AWS SAM, CloudFormation, GitHub Actions + OIDC, Docker multi-stage build `linux/arm64` |

---

### 4. Thời gian dự kiến & Quản trị chi phí

- **Thời gian thực hiện dự kiến:** Khoảng 2,5 – 3,5 giờ (bao gồm cả phần Realtime & CI/CD).
- **Chi phí cơ bản trên AWS:** Lambda, API Gateway HTTP API, S3, CloudFront, SQS, SNS, SSM Standard và CloudWatch đều nằm trong hạn mức miễn phí với lưu lượng workshop. Khoản phí đáng kể nhất là **AWS WAF** (khoảng $5/Web ACL + $1/rule = **$9,00/tháng**, tính theo giờ sử dụng thực tế).
- **Chi phí Stack Realtime tùy chọn:** **ALB + Fargate ARM64 + 3 địa chỉ IPv4 công khai** tiêu tốn khoảng **$1,26/ngày** ($38,40/tháng nếu chạy 24/7). Chỉ bật stack này khi trình diễn và xóa ngay ở **Mục 5.9**.
