---
title: "Worklog Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Tuần 1: Nền tảng Cloud, Hạ tầng toàn cầu AWS, AWS CLI & EC2 cơ bản

### Mục tiêu tuần 1:

* Làm quen với mentor và các thành viên trong chương trình First Cloud AI Journey (FCAJ) 2026.
* Nắm vững khái niệm Điện toán đám mây, Mô hình chia sẻ trách nhiệm (Shared Responsibility Model) và hạ tầng toàn cầu của AWS.
* Thiết lập, bảo mật tài khoản AWS, cài đặt AWS CLI v2 và thao tác tài nguyên song song qua Console & CLI.
* Khởi tạo, kết nối và quản lý máy ảo Amazon EC2 cùng ổ đĩa Amazon EBS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tham gia buổi định hướng cùng mentor và team FCAJ <br> - Nắm rõ nội quy thực tập, lộ trình học 12 tuần và quy trình viết báo cáo bằng Git/Hugo <br> - Tìm hiểu các mô hình Cloud (IaaS, PaaS, SaaS) & Shared Responsibility Model | 14/09/2026 | 14/09/2026 | <https://cloudjourney.awsfcaj.com/vi/> |
| 3 | - Tìm hiểu AWS Global Infrastructure (Region, Availability Zone, Edge Location, Local Zone) <br> - Tổng quan các nhóm dịch vụ cốt lõi: Compute, Storage, Networking, Database, Security | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsfcaj.com/vi/1-explore/> <br> <https://docs.aws.amazon.com/> |
| 4 | - Bảo mật tài khoản AWS: bật MFA cho tài khoản root, thiết lập cảnh báo chi phí qua AWS Budgets <br> - **Thực hành:** Cài AWS CLI v2, cấu hình thông tin xác thực (`aws configure`), kiểm tra phiên làm việc bằng `aws sts get-caller-identity` | 16/09/2026 | 16/09/2026 | <https://000007.awsfcaj.com/vi/> <br> <https://000011.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/cli/> |
| 5 | - Học kiến thức Amazon EC2: AMI, các dòng Instance (T/M/C/R), Key Pair, Security Group, User Data, Elastic IP <br> - Tìm hiểu các loại ổ đĩa EBS (`gp3`, `io2`) và cơ chế Snapshot | 17/09/2026 | 17/09/2026 | <https://000004.awsfcaj.com/vi/> |
| 6 | - **Thực hành:** Tạo EC2 Amazon Linux, kết nối bằng SSH và EC2 Instance Connect <br> - Cài đặt Nginx tự động qua User Data, gắn/format/mount thêm EBS volume, tạo snapshot và dọn dẹp tài nguyên sau lab | 18/09/2026 | 18/09/2026 | <https://000004.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 1:

* Hoàn tất hòa nhập với team FCAJ và nắm rõ lộ trình học AWS hướng Backend trong 3 tháng.
* Kích hoạt MFA và tạo cảnh báo ngân sách (AWS Budgets) giúp kiểm soát chi phí Free Tier an toàn.
* Cài đặt thành công AWS CLI v2 và thực hành thành thạo các lệnh kiểm tra vùng, EC2, key pair (`aws ec2 describe-regions`, `aws ec2 describe-instances`).
* Tự triển khai được máy chủ EC2 chạy web service, gắn thêm ổ đĩa EBS (`mkfs`, `mount`), sao lưu snapshot và giải phóng tài nguyên đúng cách.
