---
title: "Workshop"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Triển khai Student Flea Market trên AWS: Kiến trúc Serverless & Bảo mật Edge

Chào mừng bạn đến với bài thực hành triển khai hệ thống **Student Flea Market** — nền tảng chợ đồ cũ dành cho sinh viên theo kiến trúc Cloud-Native (`student-flea-market-be` dùng ASP.NET Core 8 và `student-flea-market-fe` dùng Next.js 16).

Workshop này hướng dẫn bạn từng bước dựng hạ tầng trên AWS bằng **AWS SAM** và **CloudFormation**, kết hợp kiểm tra trực quan từng dịch vụ trên **AWS Management Console**, tự động hóa CI/CD, kiểm thử toàn luồng (E2E) và dọn dẹp tài nguyên an toàn.

### Điểm nổi bật trong kiến trúc

- **Phân phối Edge & Bảo vệ Origin:** **Amazon CloudFront** vừa phân phối ảnh WebP vừa đóng vai trò cổng công khai duy nhất cho `/api/*` và `/hubs/*`, được bảo vệ bởi **AWS WAF** (`us-east-1`) và khóa truy cập trực tiếp bằng header `X-Origin-Verify`.
- **Media Pipeline trực tiếp lên S3:** Trình duyệt upload ảnh thẳng vào bucket **Amazon S3** riêng tư (`raw/`) thông qua presigned POST policy (hiệu lực 10 phút); hàm **AWS Lambda** (`ImageProcessor` dùng Magick.NET) tự động nén thành bản WebP `480px` và `1600px` tại `processed/`, đẩy lỗi xử lý vào **Amazon SQS**.
- **Serverless API & Pooler ngoài VPC:** Toàn bộ ASP.NET Core 8 Web API chạy theo nhu cầu trên **AWS Lambda** sau **Amazon API Gateway HTTP API**, nạp secret lúc cold start từ **AWS Systems Manager Parameter Store** (`SecureString` + KMS) và kết nối **Supabase PostgreSQL** qua transaction pooler mà không cần NAT Gateway.
- **Chat Realtime tùy chọn (ECS Fargate):** Stack `realtime` tùy chọn chạy chính container API đó (`linux/arm64`) trên **Amazon ECS Fargate** sau **Application Load Balancer (ALB)** phục vụ SignalR `/hubs/chat` khi demo, và tự chuyển về REST khi tắt để tiết kiệm chi phí.
- **CI/CD không lưu Access Key:** **GitHub Actions** xác thực qua **AWS IAM OIDC** để kiểm thử, build và deploy backend; **Vercel** tự động triển khai giao diện Next.js static export.
- **Giám sát, Kiểm toán & Tối ưu chi phí:** Tích hợp **Amazon CloudWatch** logs/alarms, **Amazon SNS** email, **AWS CloudTrail**, **IAM Access Analyzer** và **AWS Budgets**.

### Nội dung Workshop

1. [Tổng quan & Kiến trúc](5.1-workshop-overview/)
2. [Chuẩn bị (Prerequisites)](5.2-prerequisites/)
3. [Pipeline ảnh & Lưu trữ (S3, Lambda, CloudFront)](5.3-media-pipeline/)
4. [Database, Secrets & Serverless API](5.4-serverless-api/)
5. [Bảo mật Edge với AWS WAF](5.5-edge-security/)
6. [Xử lý Realtime tùy chọn (ECS Fargate & ALB)](5.6-realtime-compute/)
7. [Tự động hóa CI/CD (GitHub OIDC & Vercel)](5.7-deployment-automation/)
8. [Kiểm thử toàn luồng & Giám sát](5.8-end-to-end-testing/)
9. [Dọn dẹp tài nguyên](5.9-cleanup/)
