---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Tuần 9: Giám sát hệ thống (Observability), Bảo mật Cloud & Tối ưu chi phí

### Mục tiêu tuần 9:

* Triển khai giám sát toàn diện (Metrics, Logs, Traces, Audit) bằng Amazon CloudWatch, AWS X-Ray và AWS CloudTrail.
* Bảo vệ thông tin nhạy cảm, khóa mã hóa và API công khai bằng AWS KMS, Secrets Manager, Parameter Store và AWS WAF.
* Vận dụng 6 trụ cột của AWS Well-Architected Framework cùng các công cụ kiểm soát, tối ưu chi phí.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học Amazon CloudWatch: Metrics, Custom Metrics & EMF, Log Group, truy vấn Logs Insights, Dashboard, Metric/Composite Alarm <br> - Cấu hình cảnh báo SNS khi tỷ lệ lỗi 5xx hoặc độ trễ API vượt ngưỡng | 09/11/2026 | 09/11/2026 | <https://000008.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/cloudwatch/> |
| 3 | - Tìm hiểu Distributed Tracing với AWS X-Ray (Trace, Segment, Subsegment, Service Map) cho API Gateway/Lambda/DynamoDB <br> - Học AWS CloudTrail (Management Events vs Data Events, Event History) để kiểm toán lịch sử thao tác API | 10/11/2026 | 10/11/2026 | <https://000140.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/xray/> <br> <https://docs.aws.amazon.com/cloudtrail/> |
| 4 | - Học AWS KMS (khóa đối xứng/bất đối xứng, envelope encryption) và quản lý bí mật (AWS Secrets Manager có auto-rotation vs SSM Parameter Store) <br> - Tổng quan AWS WAF (Managed Rules, Rate Limiting), Amazon GuardDuty và AWS Security Hub | 11/11/2026 | 11/11/2026 | <https://000033.awsfcaj.com/vi/> <br> <https://000096.awsfcaj.com/vi/> <br> <https://000026.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/kms/> <br> <https://docs.aws.amazon.com/secretsmanager/> |
| 5 | - Nghiên cứu 6 trụ cột AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) <br> - Thực hành đọc báo cáo AWS Cost Explorer, Trusted Advisor và bài toán tối ưu chi phí | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| 6 | - **Thực hành:** Bật JSON structured logging + X-Ray tracing cho Lambda API, dùng CloudWatch Logs Insights phân tích độ trễ P95 <br> - Đưa secret vào Secrets Manager và gắn AWS WAF Web ACL giới hạn tần suất request | 13/11/2026 | 13/11/2026 | <https://000036.awsfcaj.com/vi/> <br> <https://000096.awsfcaj.com/vi/> <br> <https://000026.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 9:

* Thiết lập được hệ thống log có cấu trúc, truy vấn nhanh bằng CloudWatch Logs Insights và cảnh báo sớm khi xảy ra lỗi.
* Sử dụng thành thạo AWS X-Ray Service Map để khoanh vùng điểm nghẽn cổ chai giữa API Gateway, Lambda và cơ sở dữ liệu.
* Loại bỏ hoàn toàn secret cứng trong code/env nhờ tích hợp Secrets Manager, SSM Parameter Store và mã hóa KMS.
* Biết cách rà soát kiến trúc theo 6 trụ cột Well-Architected và theo dõi chi phí định kỳ qua Cost Explorer.
