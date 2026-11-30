---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Tuần 11: Triển khai dự án cuối kỳ, Tích hợp toàn diện & Kiểm thử hiệu năng

### Mục tiêu tuần 11:

* Chốt kiến trúc tổng thể cho dự án cuối kỳ, bảng dự toán chi phí và bộ mã nguồn Infrastructure as Code.
* Triển khai và kết nối hoàn chỉnh các dịch vụ backend, xác thực người dùng, lưu trữ và giám sát vận hành.
* Rà soát bảo mật, kiểm thử chịu tải, giả lập lỗi và tối ưu hiệu năng cũng như chi phí vận hành.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chốt sơ đồ kiến trúc cuối kỳ, thiết kế schema cơ sở dữ liệu, đặc tả API và phân quyền IAM tối thiểu <br> - Lập và đối chiếu dự toán chi phí hàng tháng trên AWS Pricing Calculator | 23/11/2026 | 23/11/2026 | <https://calculator.aws/> <br> <https://docs.aws.amazon.com/wellarchitected/> |
| 3 | - Khởi tạo toàn bộ tài nguyên hạ tầng AWS bằng Infrastructure as Code (AWS CDK / CloudFormation) <br> - Hoàn thiện code các API backend, kết nối database, xác thực Cognito và tác vụ xử lý bất đồng bộ | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/cdk/> |
| 4 | - Kiểm thử tích hợp toàn luồng (end-to-end) từ giao diện đến API Gateway/ALB, tầng xử lý và lưu trữ dữ liệu <br> - Gia cố bảo mật: siết chặt CORS & Security Group, đưa thông tin nhạy cảm vào Secrets Manager, kiểm tra cô lập private subnet | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsfcaj.com/vi/3-optimize/> |
| 5 | - Thực hiện load test và đo độ trễ API; theo dõi biểu đồ CloudWatch, trace trên X-Ray và mức tải DynamoDB/RDS <br> - Giả lập các tình huống lỗi (JWT hết hạn, dữ liệu sai định dạng, đẩy message vào SQS DLQ) và tinh chỉnh timeout/RAM | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| 6 | - Khắc phục toàn bộ lỗi phát sinh sau khi test tải và kiểm chứng hoạt động của CloudWatch Alarms <br> - Rà soát chi phí thực tế trong AWS Cost Explorer và chuẩn bị môi trường staging sẵn sàng cho buổi duyệt thử | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/cost-management/> |

### Kết quả đạt được tuần 11:

* Triển khai hoàn chỉnh hệ thống backend dự án cuối kỳ trên AWS bằng IaC, đảm bảo có thể dựng lại nhanh và kiểm soát quyền chặt chẽ.
* Kiểm chứng thông suốt luồng tích hợp giữa xác thực, xử lý API, lưu trữ và hàng đợi xử lý nền.
* Phát hiện và tối ưu kịp thời các điểm chậm nhờ dữ liệu phân tích từ CloudWatch Logs Insights và AWS X-Ray.
* Đảm bảo chi phí vận hành thực tế bám sát ước tính trên AWS Pricing Calculator trước khi bước vào tuần tổng kết.
