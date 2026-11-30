---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Tuần 3: Cân bằng tải (ELB), Auto Scaling, Route 53 & CloudFront

### Mục tiêu tuần 3:

* Xây dựng kiến trúc có tính sẵn sàng cao (High Availability) và chịu lỗi bằng Elastic Load Balancing (ELB) kết hợp EC2 Auto Scaling.
* Hiểu cách quản trị DNS và các chiến lược điều hướng truy cập toàn cầu với Amazon Route 53.
* Tăng tốc phân phối nội dung và bảo mật HTTPS tại biên mạng (Edge) bằng Amazon CloudFront và AWS Certificate Manager (ACM).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu các loại Load Balancer: Application Load Balancer (Layer 7), Network Load Balancer (Layer 4), Gateway Load Balancer <br> - Học cách cấu hình Target Group, Health Check, Listener và quy tắc định tuyến theo Path/Host | 28/09/2026 | 28/09/2026 | <https://000101.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/elasticloadbalancing/> |
| 3 | - Tìm hiểu EC2 Auto Scaling: Launch Template, Auto Scaling Group (ASG), các ngưỡng Desired/Min/Max <br> - Học các chính sách co giãn (Target Tracking, Step, Scheduled Scaling) và cơ chế Health Check Grace Period | 29/09/2026 | 29/09/2026 | <https://000006.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/autoscaling/> |
| 4 | - **Thực hành:** Triển khai ALB ở public subnet phân tải cho ASG chạy EC2 backend nằm ở private subnet <br> - Thử nghiệm tắt đột ngột instance và tạo tải CPU để kiểm chứng cơ chế tự phục hồi và tự mở rộng (scale-out) | 30/09/2026 | 30/09/2026 | <https://000006.awsfcaj.com/vi/> |
| 5 | - Học Amazon Route 53: Public/Private Hosted Zone, phân biệt Alias và CNAME, Health Check và Routing Policies (Simple, Weighted, Latency, Failover, Geolocation) <br> - Tìm hiểu cấp phát và gia hạn chứng chỉ SSL/TLS miễn phí qua AWS Certificate Manager (ACM) | 01/10/2026 | 01/10/2026 | <https://000010.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/route53/> |
| 6 | - Tìm hiểu Amazon CloudFront: Distribution, Edge Location, Origin (ALB & S3), Cache Policy, TTL, Invalidation và Origin Access Control (OAC) <br> - **Thực hành:** Gắn CloudFront trước ALB/S3 và kiểm tra phản hồi cache (`X-Cache: Hit/Miss`) | 02/10/2026 | 02/10/2026 | <https://000094.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/cloudfront/> |

### Kết quả đạt được tuần 3:

* Triển khai hoàn chỉnh cụm backend Multi-AZ phía sau ALB, cô lập hoàn toàn máy chủ backend trong private subnet và chỉ mở Security Group cho phép ALB truy cập vào port ứng dụng.
* Kiểm chứng thực tế khả năng tự thay thế instance lỗi và tự động scale theo tải CPU của Auto Scaling Group.
* Phân biệt rõ cách dùng Alias Record cho root domain trong Route 53 và lựa chọn Routing Policy phù hợp cho bài toán failover/giảm độ trễ.
* Nắm cách cấu hình CloudFront kết hợp ACM và OAC để tăng tốc tải trang, giảm tải cho Origin và bảo vệ tài nguyên phía sau.
