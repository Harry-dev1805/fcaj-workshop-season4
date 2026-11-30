---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Tuần 5: Cơ sở dữ liệu quan hệ & NoSQL (RDS, Aurora, DynamoDB, ElastiCache)

### Mục tiêu tuần 5:

* Nắm vững dịch vụ cơ sở dữ liệu quan hệ được quản lý trên AWS (Amazon RDS & Amazon Aurora), gồm cơ chế Multi-AZ và Read Replica.
* Thành thạo thiết kế bảng NoSQL trên Amazon DynamoDB (Partition Key, Sort Key, GSI/LSI và chế độ tính phí).
* Hiểu chiến lược bộ nhớ đệm với Amazon ElastiCache và quản lý kết nối bằng RDS Proxy.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học Amazon RDS: PostgreSQL/MySQL, DB Subnet Group, Parameter Group <br> - Phân biệt Multi-AZ (đồng bộ dự phòng HA) và Read Replica (bất đồng bộ mở rộng đọc), cơ chế Backup & Snapshot | 12/10/2026 | 12/10/2026 | <https://000005.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/rds/> |
| 3 | - Tìm hiểu kiến trúc Amazon Aurora: nhân bản lưu trữ 6 bản trên 3 AZ, Aurora Serverless v2, Global Database <br> - Tìm hiểu RDS Proxy để gom kết nối (connection pooling) cho backend Serverless | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/> |
| 4 | - Học Amazon DynamoDB: Partition Key & Sort Key, chế độ Provisioned (RCU/WCU) vs On-Demand, LSI vs GSI, DynamoDB Streams, TTL <br> - Thực hành thiết kế khóa truy vấn theo access pattern và tránh Full Table Scan | 14/10/2026 | 14/10/2026 | <https://000060.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/dynamodb/> |
| 5 | - Tìm hiểu Amazon ElastiCache (Redis/Valkey vs Memcached): mô hình Cache-Aside, Write-Through, lưu session & rate-limit <br> - Tổng quan AWS Database Migration Service (DMS) để chuyển đổi CSDL lên AWS | 15/10/2026 | 15/10/2026 | <https://000061.awsfcaj.com/vi/> <br> <https://000043.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/elasticache/> |
| 6 | - **Thực hành:** Triển khai RDS PostgreSQL trong private subnet chỉ mở Security Group cho tầng backend <br> - Kết nối qua SSM port-forwarding/EC2, tạo bảng DynamoDB có GSI và thực hiện truy vấn CRUD bằng AWS CLI & SDK | 16/10/2026 | 16/10/2026 | <https://000005.awsfcaj.com/vi/> <br> <https://000060.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 5:

* Triển khai thành công Amazon RDS PostgreSQL nằm hoàn toàn trong private subnet và kiểm thử kết nối an toàn từ backend.
* Nắm rõ khác biệt giữa Multi-AZ và Read Replica, đồng thời hiểu vai trò của RDS Proxy giúp Lambda không làm cạn kiệt connection của DB.
* Thiết kế được cấu trúc khóa DynamoDB và Global Secondary Index (GSI) tối ưu cho truy vấn độ trễ thấp (single-digit millisecond).
* Biết cách áp dụng Amazon ElastiCache (Redis/Valkey) theo mô hình Cache-Aside để giảm tải đọc cho CSDL chính.
