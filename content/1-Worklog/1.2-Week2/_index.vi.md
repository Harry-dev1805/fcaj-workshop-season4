---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Tuần 2: Quản trị truy cập IAM & Thiết kế mạng Amazon VPC

### Mục tiêu tuần 2:

* Làm chủ các khái niệm AWS IAM và áp dụng nguyên tắc phân quyền tối thiểu (Principle of Least Privilege).
* Thiết kế và cấu hình mạng ảo cô lập bằng Amazon VPC (CIDR, Subnet, Route Table, IGW, NAT Gateway).
* Phân biệt Security Group với Network ACL và thực hành truy cập instance trong private subnet an toàn qua Session Manager.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu các thành phần IAM: User, Group, Role, Identity-based vs Resource-based Policy, STS temporary credentials <br> - Thực hành viết IAM Policy dạng JSON và kiểm tra quyền bằng IAM Policy Simulator | 21/09/2026 | 21/09/2026 | <https://000002.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/iam/> |
| 3 | - Học kiến trúc Amazon VPC: chia dải IPv4 CIDR, phân tách Public Subnet & Private Subnet trên nhiều AZ <br> - Tìm hiểu Internet Gateway (IGW), NAT Gateway và cơ chế định tuyến trong Route Table | 22/09/2026 | 22/09/2026 | <https://000003.awsfcaj.com/vi/> |
| 4 | - So sánh Security Group (stateful) và Network ACL (stateless) <br> - Tìm hiểu mô hình truy cập máy chủ nội bộ: Bastion Host vs AWS Systems Manager (SSM) Session Manager không cần mở cổng 22 | 23/09/2026 | 23/09/2026 | <https://000058.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/vpc/> |
| 5 | - **Thực hành:** Tự dựng VPC (`10.0.0.0/16`) gồm 2 Public Subnet và 2 Private Subnet ở 2 AZ <br> - Cấu hình IGW, NAT Gateway, Route Table và gắn IAM Instance Profile để vào EC2 private bằng SSM Session Manager | 24/09/2026 | 24/09/2026 | <https://000003.awsfcaj.com/vi/> <br> <https://000058.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu VPC Peering, Transit Gateway, VPC Flow Logs và AWS PrivateLink / VPC Endpoints (Gateway & Interface) <br> - Kiểm tra luồng mạng nội bộ từ private subnet ra S3/Internet và xóa NAT Gateway/EIP sau lab | 25/09/2026 | 25/09/2026 | <https://000111.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/vpc/> |

### Kết quả đạt được tuần 2:

* Nắm chắc thứ tự đánh giá quyền trong IAM (`Explicit Deny > Explicit Allow > Implicit Deny`) và sử dụng IAM Role thay cho hardcode Access Key trên EC2.
* Tự thiết kế được hạ tầng VPC Multi-AZ tách bạch tầng Public (LB/NAT) và tầng Private (Backend/DB).
* Kết nối an toàn vào EC2 trong private subnet bằng AWS SSM Session Manager mà không cần Public IP hay mở port SSH.
* Hiểu rõ vai trò của VPC Endpoint (Gateway & Interface) trong việc kết nối dịch vụ AWS nội bộ và tối ưu chi phí NAT Gateway.
