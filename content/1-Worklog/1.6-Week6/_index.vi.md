---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Tuần 6: Backend Serverless với Lambda, API Gateway, Cognito & Step Functions

### Mục tiêu tuần 6:

* Nắm vững cơ chế thực thi và tối ưu hiệu năng của điện toán phi máy chủ (Serverless) với AWS Lambda.
* Thiết kế REST/HTTP API bảo mật và tự động mở rộng bằng Amazon API Gateway kết hợp xác thực Amazon Cognito.
* Điều phối các quy trình xử lý backend nhiều bước có khả năng chịu lỗi bằng AWS Step Functions.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học cơ chế bên trong AWS Lambda: vòng đời microVM, Cold Start vs Warm Start, mối liên hệ Memory và vCPU, Lambda Layer, Provisioned Concurrency <br> - Cấu hình Lambda Execution Role theo nguyên tắc ít quyền nhất | 19/10/2026 | 19/10/2026 | <https://000022.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/lambda/> |
| 3 | - Tìm hiểu Amazon API Gateway: so sánh REST API và HTTP API, Lambda Proxy Integration, Stage, Throttling, CORS và Request Validation <br> - Phân biệt Edge-optimized, Regional và Private API Endpoint | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 4 | - Học Amazon Cognito: User Pools (đăng ký/đăng nhập, MFA, JWT ID/Access/Refresh token, OAuth 2.0) vs Identity Pools (cấp AWS credentials tạm thời) <br> - Cấu hình Cognito/JWT Authorizer trên API Gateway để bảo vệ API | 21/10/2026 | 21/10/2026 | <https://000081.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/cognito/> |
| 5 | - **Thực hành:** Xây dựng Backend CRUD API Serverless gồm API Gateway + AWS Lambda + DynamoDB <br> - Tích hợp xác thực Amazon Cognito và kiểm thử gọi API với JWT Bearer Token qua Postman/`curl` | 22/10/2026 | 22/10/2026 | <https://000133.awsfcaj.com/vi/> <br> <https://000078.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu AWS Step Functions: ngôn ngữ ASL, Standard vs Express Workflow, các trạng thái Task/Choice/Parallel/Map, xử lý lỗi Retry & Catch <br> - Xây dựng workflow mẫu điều phối nhiều hàm Lambda và lưu trạng thái vào DynamoDB | 23/10/2026 | 23/10/2026 | <https://000047.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/step-functions/> |

### Kết quả đạt được tuần 6:

* Hoàn thiện một backend CRUD API chuẩn Serverless (API Gateway + Lambda + DynamoDB) mà không cần vận hành hạ tầng server.
* Tích hợp xác thực JWT qua Amazon Cognito User Pool, bảo vệ toàn bộ endpoint ghi/xóa dữ liệu ở API Gateway.
* Nắm vững kỹ thuật giảm thiểu Cold Start cho Lambda (tối ưu dung lượng gói code, khởi tạo SDK client ngoài handler, cân chỉnh RAM hợp lý).
* Biết cách tách nghiệp vụ phức tạp thành state machine bằng AWS Step Functions với cơ chế tự động thử lại và bắt lỗi rõ ràng.
