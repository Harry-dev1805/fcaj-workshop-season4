---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Tuần 7: Kiến trúc hướng sự kiện (SQS, SNS, EventBridge) & Container (Docker, ECR, ECS)

### Mục tiêu tuần 7:

* Thiết kế hệ thống backend tách rời (decoupled) và chịu lỗi cao bằng Amazon SQS, SNS và EventBridge.
* Đóng gói ứng dụng backend bằng Docker và quản lý image an toàn trên Amazon ECR.
* Triển khai và tự động mở rộng microservice chạy container trên Amazon ECS với AWS Fargate.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học Amazon SQS (hàng đợi Standard vs FIFO, Visibility Timeout, Long Polling, Dead-Letter Queue) và Amazon SNS (mô hình Pub/Sub fan-out) <br> - Thiết kế worker xử lý bất đồng bộ đảm bảo tính idempotent khi nhận lại message | 26/10/2026 | 26/10/2026 | <https://000077.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/sqs/> |
| 3 | - Tìm hiểu Amazon EventBridge: Default/Custom Event Bus, Event Pattern lọc sự kiện theo JSON payload, EventBridge Pipes và Scheduler <br> - So sánh khi nào dùng SNS+SQS Fan-out và khi nào dùng EventBridge | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 4 | - Ôn tập tối ưu Docker: multi-stage `Dockerfile`, `.dockerignore`, chạy user không phải root, tối ưu layer cache <br> - **Thực hành:** Build image backend gọn nhẹ, đẩy lên Amazon ECR private và bật quét lỗ hổng image (Image Scanning) | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/ecr/> |
| 5 | - Học Amazon ECS & AWS Fargate: Cluster, Task Definition, Service, phân biệt Task Role và Task Execution Role, tích hợp ALB và Service Auto Scaling <br> - So sánh ECS EC2 Launch Type, ECS Fargate và tổng quan Amazon EKS | 29/10/2026 | 29/10/2026 | <https://000016.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/ecs/> |
| 6 | - **Thực hành:** Triển khai backend container từ ECR lên ECS Fargate phía sau ALB <br> - Tích hợp hàng đợi SQS + Dead-Letter Queue (DLQ) kết nối Lambda worker để xử lý tác vụ nền bất đồng bộ | 30/10/2026 | 30/10/2026 | <https://000067.awsfcaj.com/vi/> <br> <https://000083.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 7:

* Tách được các tác vụ nặng ra khỏi luồng HTTP đồng bộ nhờ SQS kết hợp Dead-Letter Queue (DLQ) để giữ lại message lỗi phục vụ debug.
* Nắm vững mô hình SNS fan-out và EventBridge routing để mở rộng hệ thống microservice mà không làm tăng phụ thuộc giữa các dịch vụ.
* Đóng gói thành công backend bằng multi-stage Docker build, giảm kích thước image và đẩy lên kho riêng tư Amazon ECR.
* Triển khai chạy ổn định dịch vụ container trên AWS Fargate sau ALB mà không cần tự quản lý hay vá lỗi máy chủ EC2 bên dưới.
