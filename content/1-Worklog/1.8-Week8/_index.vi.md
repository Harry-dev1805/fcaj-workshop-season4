---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Tuần 8: Infrastructure as Code (CloudFormation, AWS CDK, SAM) & CI/CD

### Mục tiêu tuần 8:

* Tự động hóa khởi tạo hạ tầng AWS nhất quán và tái sử dụng được bằng Infrastructure as Code (CloudFormation, AWS CDK, AWS SAM).
* Thiết kế quy trình CI/CD tự động kiểm thử, đóng gói container/serverless và triển khai không gián đoạn (Blue/Green, Canary).
* Kết nối GitHub Actions tới AWS an toàn bằng cơ chế xác thực OIDC thay cho IAM Access Key tĩnh.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học AWS CloudFormation: cấu trúc template YAML (`Parameters`, `Resources`, `Outputs`, hàm nội tại `Ref`/`Fn::Sub`), vòng đời Stack, Change Set và Drift Detection <br> - Viết và triển khai template tạo VPC + S3 có tham số hóa | 02/11/2026 | 02/11/2026 | <https://000037.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AWSCloudFormation/> |
| 3 | - Tìm hiểu AWS CDK và AWS SAM: phân cấp Construct (L1/L2/L3), `cdk bootstrap`, `cdk synth`, `cdk diff`, `cdk deploy` và chạy test local với `sam local invoke` <br> - So sánh IaC khai báo thuần (CloudFormation/SAM) với IaC bằng code (CDK) | 03/11/2026 | 03/11/2026 | <https://000038.awsfcaj.com/vi/> <br> <https://000080.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/cdk/> <br> <https://docs.aws.amazon.com/serverless-application-model/> |
| 4 | - Tìm hiểu bộ dịch vụ CI/CD trên AWS: CodeConnections (kết nối GitHub), CodeBuild (`buildspec.yml`), CodeDeploy (Blue/Green & Canary) và CodePipeline <br> - Hiểu quy trình đẩy code qua các môi trường (`dev` -> `staging` -> `prod`) | 04/11/2026 | 04/11/2026 | <https://000017.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/codepipeline/> |
| 5 | - Tìm hiểu cấu hình GitHub Actions xác thực với AWS thông qua IAM OIDC Identity Provider (không lưu Access Key dài hạn) <br> - **Thực hành:** Thiết lập workflow GitHub Actions tự động kiểm tra code/test và build dự án Hugo | 05/11/2026 | 05/11/2026 | <https://docs.github.com/actions> |
| 6 | - **Thực hành:** Dùng AWS CDK định nghĩa và triển khai trọn bộ stack API Gateway + Lambda + DynamoDB (`cdk deploy`) <br> - Kiểm tra thay đổi hạ tầng bằng `cdk diff` trước khi cập nhật và dọn sạch toàn bộ stack bằng `cdk destroy` | 06/11/2026 | 06/11/2026 | <https://000038.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 8:

* Chuyển từ thao tác thủ công trên Console sang quản lý hạ tầng bằng mã nguồn (IaC) giúp tái tạo môi trường nhanh và hạn chế sai sót cấu hình.
* Biết cách xem trước tác động thay đổi hạ tầng qua Change Set và `cdk diff` trước khi áp dụng lên môi trường thật.
* Nắm rõ cách thiết kế pipeline CI/CD an toàn với OIDC federation giữa GitHub Actions và AWS IAM Role.
* Tự viết, triển khai và thu hồi toàn bộ stack backend Serverless bằng lệnh `cdk deploy` và `cdk destroy`.
