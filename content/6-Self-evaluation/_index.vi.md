---
title: "Tự đánh giá"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong suốt thời gian thực tập tại **Công ty TNHH Amazon Web Services Viet Nam** (chương trình **First Cloud AI Journey 2026**) từ **14/09/2026** đến **14/12/2026**, tôi đã có cơ hội bước ra khỏi phạm vi các môn học ở trường để tiếp cận cách xây dựng và vận hành hệ thống trong môi trường làm việc thực tế.

Trước đây, các dự án tôi từng làm ở trường còn khá thô sơ và chưa sử dụng bất kỳ dịch vụ lưu trữ hay hạ tầng đám mây nào của AWS. Thông qua kỳ thực tập và quá trình tham gia xây dựng **Student Flea Market** - nền tảng trao đổi đồ cũ cho sinh viên với frontend **Next.js**, backend **ASP.NET Core** và hạ tầng Serverless/Container trên **AWS**.Tôi đã nâng cấp rõ rệt tư duy của mình về một **dự án chuẩn enterprise** từ khâu thiết kế kiến trúc, viết Infrastructure as Code cho đến triển khai, bảo mật, giám sát và tối ưu chi phí.

Bên cạnh đó, kỹ năng **full-stack development** của tôi được cải thiện rất nhiều, đồng thời tôi học được cách **ứng dụng AI một cách thực tiễn** (chuẩn hóa ngữ cảnh và kiểm chứng độc lập thay vì phụ thuộc thụ động) cũng như cách **quản lý và điều phối đội nhóm** (chia task, quy ước Git, đồng bộ API và cùng review với team). Đặc biệt, sau những lần thử nghiệm và va vấp ban đầu khi nghịch tài nguyên cloud, tôi đã biết cách **sử dụng AWS một cách hợp lý và tiết kiệm** - chọn đúng dịch vụ cho từng nhu cầu, phân quyền IAM tối thiểu, tự động hóa dựng/hủy stack và theo dõi chi phí sát sao qua AWS Budgets.

Về tác phong, tôi luôn giữ tinh thần trách nhiệm với công việc được giao, tuân thủ nội quy và tích cực trao đổi cùng mentor, đồng đội để nâng cao hiệu quả chung.

### Các công nghệ đã áp dụng trong dự án

| Mảng | Công nghệ sử dụng | Kết quả đã thực hiện |
| --- | --- | --- |
| **Frontend** | Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, Zustand, React Hook Form, Zod | Xây dựng giao diện marketplace responsive, quản lý state server/client, kiểm tra dữ liệu form, xuất static và triển khai lên Vercel. |
| **Backend** | ASP.NET Core 8, Entity Framework Core, Npgsql, JWT, FluentValidation, Mapster, Serilog, SignalR | Tổ chức solution theo Clean Architecture (API, Application, Domain, Infrastructure); triển khai JWT + refresh token, OTP email, đăng nhập Google, chat realtime và automated tests. |
| **Database** | PostgreSQL trên Supabase | Thiết kế mô hình dữ liệu, chạy EF Core migrations, kết nối Lambda qua transaction pooler và sao lưu bằng `pg_dump`. |
| **Compute & API** | AWS Lambda, Amazon API Gateway (HTTP API) | Đưa toàn bộ .NET API chạy serverless trên Lambda và cấu hình CORS cùng throttling. |
| **Media** | Amazon S3, ImageProcessor Lambda (Magick.NET), Amazon CloudFront (OAC) | Hỗ trợ upload trực tiếp bằng presigned URL, chuyển đổi ảnh sang WebP hướng sự kiện và phân phối qua CDN từ S3 bucket private. |
| **Security** | AWS WAF, SSM Parameter Store + KMS, IAM, IAM Access Analyzer, AWS CloudTrail | Đặt API phía sau CloudFront + WAF kèm header xác thực origin, đưa secret vào SecureString, áp dụng least privilege và bật audit log. |
| **Monitoring** | Amazon CloudWatch, Amazon SNS, Amazon SQS | Thiết lập structured logs, cảnh báo lỗi/throttles/độ trễ, hàng đợi xử lý lỗi cho luồng nén ảnh và thông báo qua email. |
| **Containers** | Amazon ECS Fargate, Application Load Balancer, Amazon ECR, AWS CodeBuild, Docker | Chạy SignalR hub trên ARM64 Fargate, build image bằng CodeBuild và giới hạn ALB chỉ nhận traffic từ CloudFront. |
| **IaC & DevOps** | AWS SAM, AWS CloudFormation, LocalStack, PowerShell, Git/GitHub | Viết các stack cho media, API, WAF, realtime và build; giả lập S3/Lambda cục bộ bằng LocalStack; viết script deploy và teardown tự động. |
| **Cost** | AWS Budgets, Cost Explorer | Theo dõi mức credit $170, chọn Vercel/Supabase thay cho Amplify/RDS và chỉ bật stack realtime khi demo. |

Để phản ánh khách quan quá trình thực tập, tôi xin tự đánh giá bản thân theo các tiêu chí sau:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Nắm vững tư duy kiến trúc dự án enterprise, phát triển full-stack và vận hành dịch vụ AWS thực tế | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu nhanh kiến thức mới về Cloud/AI và rút kinh nghiệm thực tế từ quá trình thử nghiệm | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Chủ động tìm hiểu, dựng lab, xử lý lỗi và đề xuất giải pháp kỹ thuật cho nhóm | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành đầu việc đúng tiến độ, chủ động dọn dẹp tài nguyên AWS và đảm bảo chất lượng | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ lịch trình, quy trình kỹ thuật và các nguyên tắc kiểm soát bảo mật, chi phí | ☐ | ✅ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng tiếp thu góp ý từ mentor/team và cải thiện kiến trúc sau những sai sót ban đầu | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Trình bày giải pháp, viết tài liệu/worklog rõ ràng và trao đổi mạch lạc trong nhóm | ☐ | ✅ | ☐ |
| 8 | **Hợp tác & quản lý nhóm** | Phối hợp nhịp nhàng giữa các phần việc frontend/backend/cloud và điều phối tiến độ nhóm | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng mentor, đồng nghiệp và văn hóa làm việc tại đơn vị thực tập | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Phân tích có hệ thống các vấn đề thực tế (cache, phân quyền IAM, timeout, tối ưu chi phí) | ✅ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Đóng góp trọn vẹn tính năng full-stack, tự động hóa IaC trên AWS và quy trình ứng dụng AI hiệu quả | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung cho toàn bộ kỳ thực tập 3 tháng | ✅ | ☐ | ☐ |

### Cần cải thiện

* Duy trì kỷ luật chặt chẽ trong việc kiểm soát tài nguyên AWS, thiết lập cảnh báo ngân sách và dọn dẹp stack tự động để tránh phát sinh chi phí ngoài ý muốn khi thử nghiệm.
* Tiếp tục đào sâu kỹ năng thiết kế hệ thống phân tán và debug chuyên sâu trên cloud, đồng thời luôn kiểm chứng kỹ các đoạn code hay cấu hình có sự hỗ trợ từ AI.
* Nâng cao thêm khả năng ước lượng thời gian, lập kế hoạch sprint và truyền đạt kỹ thuật ngắn gọn, súc tích hơn khi điều phối công việc nhóm.
