---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Tuần 4: Dịch vụ lưu trữ AWS (S3, EBS, EFS) & Kết nối Hybrid

### Mục tiêu tuần 4:

* Nắm vững dịch vụ lưu trữ đối tượng Amazon S3, các tầng lưu trữ (Storage Classes), vòng đời dữ liệu và cơ chế bảo mật.
* So sánh chính xác Block Storage (EBS), Shared File Storage (EFS) và Object Storage (S3) cho từng bài toán backend.
* Tìm hiểu các phương án kết nối Hybrid (Site-to-Site VPN, Direct Connect) và cơ chế đồng bộ dữ liệu S3 Replication.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học kiến thức Amazon S3: Bucket, Object Key, Metadata, tính nhất quán và Versioning <br> - So sánh các S3 Storage Classes (Standard, Standard-IA, Intelligent-Tiering, Glacier) và cấu hình Lifecycle Policy | 05/10/2026 | 05/10/2026 | <https://000057.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/s3/> |
| 3 | - Tìm hiểu bảo mật S3: Bucket Policy, Block Public Access, Presigned URL, CORS, mã hóa (`SSE-S3`, `SSE-KMS`) <br> - Thực hành upload/sync dữ liệu và tạo Presigned URL bằng AWS CLI & SDK | 06/10/2026 | 06/10/2026 | <https://000069.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/s3/> |
| 4 | - So sánh Amazon EBS (block đơn AZ), Amazon EFS (NFS đa AZ chuẩn POSIX) và Instance Store <br> - **Thực hành:** Tạo Amazon EFS và mount đồng thời vào 2 máy chủ EC2 ở 2 AZ khác nhau để chia sẻ file | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/efs/> |
| 5 | - Học S3 Cross-Region Replication (CRR), Same-Region Replication (SRR) và S3 Event Notifications <br> - Tổng quan kết nối Hybrid: AWS Site-to-Site VPN, AWS Direct Connect và AWS Storage Gateway | 08/10/2026 | 08/10/2026 | <https://000024.awsfcaj.com/vi/> <br> <https://cloudjourney.awsfcaj.com/vi/> |
| 6 | - **Thực hành:** Triển khai Static Website trên S3 private kết hợp CloudFront OAC <br> - Cấu hình S3 Lifecycle rule tự động chuyển class/xóa object cũ và dọn dẹp tài nguyên lab | 09/10/2026 | 09/10/2026 | <https://000057.awsfcaj.com/vi/> <br> <https://000094.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 4:

* Biết cách tối ưu chi phí lưu trữ S3 bằng Versioning kết hợp Lifecycle Rule chuyển đổi dữ liệu cũ sang tầng lưu trữ rẻ hơn.
* Triển khai được luồng upload/tải file an toàn qua Presigned URL và Bucket Policy chặt chẽ mà không cần mở public S3 bucket.
* Thực hành mount thành công EFS trên nhiều EC2 khác AZ để chia sẻ dữ liệu đồng bộ theo thời gian thực.
* Nắm rõ tiêu chí lựa chọn giữa S3, EBS và EFS trong kiến trúc backend thực tế cũng như cách bảo mật static frontend bằng CloudFront OAC.
