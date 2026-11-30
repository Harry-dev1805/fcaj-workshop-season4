---
title: "Database, Secrets & Serverless API"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Trong **Student Flea Market**, toàn bộ ASP.NET Core 8 Web API chạy dưới dạng một hàm **AWS Lambda** theo nhu cầu (`AddAWSLambdaHosting(LambdaEventSource.HttpApi)` trong `Program.cs`) phía sau **Amazon API Gateway HTTP API** và kết nối tới **Supabase PostgreSQL**.

### Lý do thiết kế

- **API Gateway HTTP API:** Đáp ứng đầy đủ routing REST/JSON, CORS và throttling (20 request/giây, burst 50) với chi phí thấp hơn REST API khoảng 70%, không cần API key hay usage plan.
- **Không đặt Lambda trong VPC:** Tránh hoàn toàn chi phí NAT Gateway theo giờ (khoảng $32/tháng) trong khi vẫn kết nối ổn định tới Supabase PostgreSQL qua **transaction pooler (`cổng 6543`)**.
- **SSM Parameter Store (`SecureString`):** Khi cold start, `Program.cs` nạp toàn bộ cấu hình tại `/student-market/dev/api` bằng `builder.Configuration.AddSystemsManager(ssmConfigPath)` (chế độ không optional — thiếu quyền hoặc thiếu khóa sẽ báo lỗi ngay). Secret không bao giờ nằm trong template CloudFormation hay biến môi trường Lambda, đồng thời dùng AWS managed key `aws/ssm` miễn phí.

### Các bước thực hiện

1. [Lưu Secret trong SSM Parameter Store](5.4.1-store-secrets/)
2. [Triển khai API Stack](5.4.2-deploy-api/)
3. [Kiểm thử API](5.4.3-test-api/)
