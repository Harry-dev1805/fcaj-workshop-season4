---
title: "Bản đề xuất"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Student Flea Market
## Nền tảng chợ đồ cũ dành cho sinh viên theo kiến trúc Cloud-Native

Tài liệu trình bày bản đề xuất và tổng quan kỹ thuật cho dự án **Student Flea Market** (hai kho mã nguồn thuộc tổ chức `AWS-Final-Project-Season-4` trên GitHub: **`student-flea-market-be`** với ASP.NET Core 8 Web API theo Clean Architecture + Lambda xử lý ảnh, và **`student-flea-market-fe`** với giao diện Next.js 16 static export). Các dịch vụ AWS được triển khai tại khu vực **Asia Pacific (Singapore — `ap-southeast-1`)**, riêng Web ACL của AWS WAF được đặt tại **US East (N. Virginia — `us-east-1`)**. *(Cập nhật: 30/11/2026)*

---

### 1. Tóm tắt điều hành

**Student Flea Market** là nền tảng thương mại điện tử C2C tập trung cho cộng đồng sinh viên, hỗ trợ đăng ký và xác minh tài khoản, đăng bán và tìm kiếm đồ cũ, trao đổi trực tiếp với người bán, mua trực tiếp hoặc đổi đồ kèm khoản bù chênh lệch, theo dõi giao dịch, đánh giá uy tín và báo cáo vi phạm. Hệ thống phân chia rõ bốn vai trò vận hành gồm **User**, **Moderator**, **Admin** và tài khoản dịch vụ (`ServiceAccount` cấp API key cho AI).

Kiến trúc được thiết kế theo hướng **Cloud-Native & Serverless** nhằm tối ưu chi phí vận hành trên tài khoản AWS gói Free với **$170 credit** (hiệu lực 6 tháng), hạn chế tối đa các tài nguyên tính phí theo giờ khi không có người dùng, đồng thời vẫn đảm bảo đầy đủ bảo mật ở tầng edge, giám sát tập trung, kiểm toán và quy trình triển khai Infrastructure as Code (AWS SAM/CloudFormation) kết hợp CI/CD qua GitHub Actions + OIDC.

---

### 2. Tuyên bố vấn đề

#### Vấn đề hiện tại
Sinh viên thường thanh lý giáo trình, đồ điện tử và đồ dùng ký túc xá thông qua mạng xã hội, các nhóm Facebook/Zalo hoặc mối quan hệ cá nhân. Hình thức giao dịch này còn nhiều hạn chế:
- Bài đăng nhanh chóng bị các nội dung mới đẩy xuống, thiếu bộ lọc theo danh mục, giá, độ mới và khu vực; kết quả tìm kiếm tiếng Việt có dấu và không dấu chưa đồng nhất.
- Thông tin về mô tả, tình trạng sản phẩm, giá và điểm hẹn chưa được chuẩn hóa, khiến người mua khó so sánh và xác định sản phẩm còn hàng hay đã bán.
- Việc xác minh tư cách sinh viên của người bán còn khó khăn; thiếu hệ thống đánh giá uy tín và kênh báo cáo hành vi lừa đảo.
- Quá trình thương lượng, chuyển khoản và theo dõi đơn hàng diễn ra trên nhiều kênh, thiếu nơi ghi nhận thống nhất trạng thái giao dịch.
- Chưa hỗ trợ hình thức trao đổi sản phẩm kèm khoản tiền bù chênh lệch, vốn là nhu cầu phổ biến trong cộng đồng sinh viên.
- Thiếu cơ chế kiểm duyệt để ngăn chặn tin rác, hàng cấm và tài khoản giả mạo.

#### Ràng buộc của dự án
Dự án triển khai trên tài khoản AWS gói Free với ngân sách **$170 credit** trong 6 tháng. Vì vậy, kiến trúc ưu tiên các dịch vụ được quản lý tính phí theo lượt dùng thực tế (pay-per-use) và hạn chế các tài nguyên tính phí 24/7 theo giờ (như NAT Gateway, Amazon RDS hoặc EC2 chạy liên tục).

#### Giải pháp đề xuất
- **Giao diện web (Vercel Hobby — `$0`):** Next.js 16 biên dịch dạng static export, hỗ trợ tiếng Việt và tiếng Anh, triển khai tự động qua Git.
- **Backend & API Serverless (AWS Lambda + API Gateway HTTP API):** ASP.NET Core 8 chạy trên AWS Lambda theo nhu cầu, lưu trữ dữ liệu quan hệ trên **Supabase PostgreSQL (Free, Singapore)** thông qua transaction pooler.
- **Media Pipeline hướng sự kiện (Amazon S3 + Lambda `ImageProcessor` + CloudFront OAC):** Trình duyệt tải ảnh trực tiếp lên S3 (`raw/`) bằng presigned POST policy; sự kiện `ObjectCreated` kích hoạt Lambda (Magick.NET) tạo hai phiên bản WebP (`480px` và `1600px`) vào `processed/` và phân phối qua CloudFront OAC.
- **Edge Security (CloudFront + AWS WAF + `X-Origin-Verify`):** CloudFront là điểm truy cập công khai duy nhất của API và hub; AWS WAF giới hạn tần suất và lọc tấn công phổ biến tại edge.
- **Chat linh hoạt:** Mặc định chạy REST qua Lambda; có thể bật thêm stack `realtime` tùy chọn (**SignalR trên ECS Fargate ARM64 + ALB**) trong các buổi trình diễn/chấm điểm.

##### Các nhóm tính năng theo kho mã nguồn

| Nhóm | Tính năng | Backend | Frontend |
| --- | --- | --- | --- |
| Tài khoản | Đăng ký, xác minh email bằng OTP, đăng nhập JWT + luân phiên refresh token, đăng nhập Google, khôi phục mật khẩu, hồ sơ sinh viên (trường, MSSV, ký túc xá, avatar) | `AuthController`, `ProfileController` | `login`, `register`, `forgot-password`, `profile` |
| Quyền bán | Gửi yêu cầu cấp quyền bán để Admin/Moderator xét duyệt hoặc từ chối | `SellerController`, `AdminSellerController` | `profile`, `admin/users` |
| Tin đăng | Tạo, sửa, gỡ tin; giá, độ mới, đổi đồ, điểm hẹn; tối đa 8 ảnh/tin; duyệt tin trước khi hiển thị | `ItemsController`, `ItemsForSaleController` | Trang chủ, `items/[id]` |
| Tìm kiếm | Tìm kiếm không phân biệt dấu; lọc theo danh mục, khoảng giá, độ mới, trạng thái; phân trang & đánh chỉ mục | `ItemService` | Trang chủ |
| Yêu thích & Giỏ hàng | Đồng bộ danh sách yêu thích đa thiết bị; tự động loại sản phẩm đã bán khỏi giỏ hàng | `FavoritesController` | `Cart` |
| Giao dịch | Mua trực tiếp hoặc đổi đồ kèm tiền bù; COD hoặc VietQR kèm ảnh biên lai; xác nhận 2 bên; khóa hoàn tiền hai chiều; worker nền tự động hoàn tất đơn | `TransactionsController`, `ExchangeRequestsController`, `TransactionAutoCompleteWorker` | `Transactions` |
| Chat | Trò chuyện 1-1; trả lời, sửa, thu hồi, ghim tin nhắn; cảm xúc, emoji, báo cáo; hiển thị sự kiện đơn hàng và cửa sổ chat thu gọn | `ChatController`, `ChatHub` | `Chat` |
| Uy tín & Kiểm duyệt | Đánh giá 1–5 sao sau giao dịch, báo cáo vi phạm, trao đổi với hỗ trợ viên | `ReviewsController`, `ReportsController`, `SupportController` | `Items`, `Chat` |
| Quản trị | Duyệt tin, xử lý báo cáo, cấm/gỡ cấm tài khoản, quản lý danh mục & moderator, cấp API key cho dịch vụ AI | `Admin*Controller`, `ModeratorController`, `ServiceAccountsController` | `admin`, `admin/listings`, `admin/reports`, `admin/users`, `admin/settings` |

#### Lợi ích và hiệu quả đầu tư (ROI)
- Thay thế các nhóm mua bán rời rạc bằng nền tảng có kiểm duyệt, lưu vết giao dịch rõ ràng và hỗ trợ đổi đồ đặc thù cho sinh viên.
- Chi phí cơ bản trên AWS chỉ khoảng **$9,5/tháng** (khoảng $0,30/ngày khi chỉ dùng WAF), tiết kiệm hàng chục USD mỗi tháng nhờ thay NAT Gateway (khoảng $32/tháng) và RDS (khoảng $20–28/tháng) bằng Lambda ngoài VPC kết hợp Supabase Free, đồng thời chỉ bật stack realtime khi demo (**khoảng $1,26/ngày** thay vì **khoảng $38,40/tháng** nếu chạy 24/7).
- Toàn bộ chi phí vận hành trong học kỳ được giữ gọn trong hạn mức **$170 credit**, không phát sinh chi phí thẻ ngoài dự kiến.

---

### 3. Kiến trúc giải pháp

![Sơ đồ kiến trúc giải pháp Student Flea Market](/images/2-Proposal/architecture-clean.png)

#### Sơ đồ luồng hệ thống

```text
Trình duyệt ──HTTPS──▶ Vercel (Next.js static site)
   │
   ├──HTTPS──▶ CloudFront ◀── AWS WAF (us-east-1)
   │             ├── /api/*  ──(X-Origin-Verify)──▶ API Gateway HTTP API ──▶ Lambda API (.NET 8) ──▶ Supabase PostgreSQL
   │             ├── /hubs/* ──(X-Origin-Verify)──▶ ALB ──▶ ECS Fargate (SignalR, tùy chọn) ──┘
   │             └── ảnh     ──(OAC, chỉ processed/*)──▶ S3 media bucket
   └──presigned POST──▶ S3 raw/ ──ObjectCreated──▶ Lambda ImageProcessor ──▶ S3 processed/
                                                        └── khi lỗi ──▶ SQS
Lambda API, Fargate ──▶ SSM Parameter Store (KMS)      CloudWatch alarm ──▶ SNS (email)
```

#### Công nghệ và dịch vụ AWS sử dụng

| Thành phần | Công nghệ / Dịch vụ | Trách nhiệm |
| --- | --- | --- |
| Giao diện web | Next.js 16, React 19, TypeScript | Giao diện chợ đồ cũ thích ứng màn hình, hỗ trợ song ngữ Việt/Anh |
| UI & Quản lý trạng thái | Tailwind CSS 4, shadcn/ui, TanStack Query, Zustand, React Hook Form, Zod | Xây dựng UI, quản lý server/client state và kiểm tra biểu mẫu |
| Lưu trữ frontend | Vercel (Hobby) | Host static site, cấp HTTPS và tự động deploy từ Git |
| Edge & CDN | Amazon CloudFront + OAC | Phân phối ảnh từ S3, định tuyến `/api/*` và hub realtime |
| Bảo vệ web | AWS WAF | Giới hạn tần suất `/api/*` (500 req/5 phút/IP); áp dụng bộ quy tắc IP reputation, common rule set, known bad inputs |
| API công khai | Amazon API Gateway HTTP API | Cổng HTTPS, định tuyến, CORS và rate limiting (`20 req/s`, burst `50`) |
| Backend | ASP.NET Core 8 trên AWS Lambda | Xác thực JWT, kiểm tra dữ liệu, xử lý nghiệp vụ, phân quyền sở hữu và cấp presigned POST |
| Dữ liệu quan hệ | Supabase PostgreSQL (Free, Singapore), EF Core 8, Npgsql | Lưu người dùng, tin đăng, giao dịch, tin nhắn, đánh giá và báo cáo |
| Lưu trữ & Xử lý ảnh | Amazon S3 + Lambda (`Magick.NET`) | Bucket riêng tư phân tách `raw/` và `processed/` (WebP `480px` & `1600px`) có versioning và mã hóa |
| Quản lý bí mật | AWS Systems Manager Parameter Store + AWS KMS | Lưu chuỗi kết nối DB, JWT key, mật khẩu SMTP và secret `X-Origin-Verify` |
| Lỗi & Giám sát | Amazon SQS, Amazon SNS, Amazon CloudWatch | Hàng đợi DLQ xử lý ảnh lỗi, structured logs, metrics và cảnh báo qua email |
| Kiểm toán & Phân quyền | AWS CloudTrail, IAM, IAM Access Analyzer | Nhật ký audit thao tác và rà soát quyền tối thiểu |
| Chat thời gian thực (tùy chọn) | Amazon ECS Fargate (ARM64), ALB | Vận hành SignalR `ChatHub` khi trình diễn |
| Build container (tùy chọn) | AWS CodeBuild, Amazon ECR | Build image API Linux ARM64 trực tiếp trên AWS |
| CI/CD & IaC | GitHub Actions + OIDC, AWS SAM & CloudFormation | Kiểm thử, build và triển khai các stack hạ tầng lặp lại nhất quán |

#### Danh mục CloudFormation / SAM Stacks

| Stack | Template | Region | Tài nguyên chính |
| --- | --- | --- | --- |
| `student-market-dev-media` | `media-pipeline.yaml` | `ap-southeast-1` | S3, Lambda ImageProcessor, SQS, CloudFront + OAC, Alarm, SNS |
| `student-market-dev` | `api.yaml` | `ap-southeast-1` | Lambda API (`1.024 MB`, `30s`), HTTP API, Log Group, Alarm |
| `student-market-dev-edge` | `edge-waf.yaml` | `us-east-1` | Web ACL AWS WAF (`scope CLOUDFRONT`) |
| `student-market-dev-realtime` *(tùy chọn)* | `realtime.yaml` | `ap-southeast-1` | ALB, ECS Fargate `0,25 vCPU / 0,5 GB` |
| `student-market-dev-build` *(tùy chọn)* | `build.yaml` | `ap-southeast-1` | ECR, CodeBuild ARM |
| `student-market-dev-github-deploy` | `github-deploy.yaml` | `ap-southeast-1` | IAM Role cho GitHub OIDC, bucket artifact |

#### Thiết kế bảo mật
- Mỗi hàm Lambda dùng một IAM Role tách biệt theo nguyên tắc đặc quyền tối thiểu; GitHub Actions xác thực bằng **OIDC**, không lưu IAM Access Key tĩnh trong GitHub.
- Mọi thao tác người dùng bảo vệ bằng JWT; backend trích xuất `userId` từ token đã xác minh để kiểm tra quyền sở hữu và vai trò quản trị.
- API chỉ nhận lưu lượng đi qua CloudFront + WAF; request gọi thẳng API Gateway không có header bí mật `X-Origin-Verify` sẽ bị từ chối.
- S3 Media bucket bật riêng tư hoàn toàn (mã hóa, Block Public Access, tắt ACL); CloudFront OAC chỉ được phép đọc trong prefix `processed/*`.
- Presigned S3 POST giới hạn hiệu lực `10 phút`, kiểm soát `object key`, định dạng (`JPEG`/`PNG`/`WebP`) và kích thước tối đa `10 MB` (`5 MB` với avatar).
- Thông tin nhạy cảm lưu bằng SSM Parameter Store `SecureString`; CORS chỉ cho phép tên miền frontend chính thức.

---

### 4. Triển khai kỹ thuật

#### Luồng người dùng & giao dịch
1. Sinh viên đăng ký tài khoản, xác minh email qua mã OTP, sau đó đăng nhập bằng email/mật khẩu hoặc tài khoản Google.
2. Để đăng bán, người dùng gửi yêu cầu cấp quyền bán cho Admin/Moderator xét duyệt.
3. Người bán tạo tin đăng (tối đa 8 ảnh), tin chờ Moderator duyệt trước khi hiển thị công khai.
4. Người mua tìm kiếm không dấu, lọc theo nhiều tiêu chí, lưu yêu thích/giỏ hàng và nhắn tin thương lượng với người bán.
5. Người mua chọn mua trực tiếp hoặc gửi đề nghị đổi đồ kèm khoản bù chênh lệch; người bán chấp nhận hoặc từ chối.
6. Hai bên thanh toán COD hoặc VietQR (kèm ảnh biên lai), xác nhận giao nhận; background worker tự động hoàn tất đơn khi đủ điều kiện.
7. Sau giao dịch, hai bên đánh giá 1–5 sao hoặc báo cáo vi phạm cho Moderator/Admin xử lý.

#### Luồng gọi API & Xử lý ảnh
- **Luồng API:** Trình duyệt tải Next.js static site trên Vercel → gọi API qua CloudFront + AWS WAF → CloudFront chèn header `X-Origin-Verify` chuyển vào API Gateway HTTP API → kích hoạt Lambda API → cold start nạp cấu hình từ SSM Parameter Store → xác thực JWT, truy vấn Supabase PostgreSQL qua transaction pooler → ghi log/metrics về CloudWatch (và cảnh báo SNS khi vượt ngưỡng). Khi bật stack realtime, frontend kết nối WebSocket `/hubs/chat` qua CloudFront → ALB → ECS Fargate và tự fallback sang REST nếu stack realtime đang tắt.
- **Luồng ảnh:** Backend cấp presigned S3 POST policy (`10 phút`) → trình duyệt upload trực tiếp vào S3 `raw/` (không đi qua Lambda API) → sự kiện `ObjectCreated` kích hoạt Lambda `ImageProcessor` sinh `thumbnail.webp` (`480px`) và `large.webp` (`1600px`) trong `processed/` → lỗi đẩy vào SQS → frontend xác nhận lưu ảnh và CloudFront phân phối ảnh có cache qua OAC.

#### Quy trình phát triển và triển khai

| Bước | Backend (`student-flea-market-be`) | Frontend (`student-flea-market-fe`) |
| --- | --- | --- |
| Phát triển cục bộ | `dotnet run` với PostgreSQL + LocalStack (giả lập S3 & Lambda) | `npm run dev` trỏ về API cục bộ |
| Quản lý mã nguồn | Phát triển trên nhánh cá nhân, merge vào `main` | Phát triển trên nhánh cá nhân, merge vào `main` |
| Kiểm thử & Build | GitHub Actions chạy `dotnet test`, sau đó `sam build` | Vercel chạy `next build` (static export) |
| Triển khai | Nhận quyền qua OIDC, chạy `sam deploy` cho stack API và kiểm tra health check | Vercel tự động triển khai lên domain production |
| Thao tác thủ công | Chạy EF Core migration lên Supabase trước khi merge (`SkipDatabaseSeed=true`); cập nhật SSM; deploy `media`, `edge`, `realtime` bằng script | Redeploy khi thay đổi `NEXT_PUBLIC_API_URL` |

---

### 5. Lộ trình & Mốc triển khai

Dự án được triển khai song song với kỳ thực tập **First Cloud AI Journey (14/09/2026 – 14/12/2026)**:

- **Tháng 1 (Tuần 1–4 | 14/09 – 09/10/2026):** Nghiên cứu nền tảng AWS (IAM, VPC, EC2, ELB/Auto Scaling, Route 53, CloudFront, S3), phân tích bài toán Student Flea Market, thiết kế kiến trúc Serverless và thử nghiệm sơ bộ trên AWS Console.
- **Tháng 2 (Tuần 5–8 | 12/10 – 06/11/2026):** Thiết kế CSDL PostgreSQL trên Supabase, xây dựng Backend ASP.NET Core 8 Clean Architecture + Frontend Next.js 16, triển khai IaC với AWS SAM/CloudFormation (`media`, `api`, `edge` WAF từ 17/11) và thiết lập CI/CD GitHub Actions + OIDC.
- **Tháng 3 (Tuần 9–12 | 09/11 – 14/12/2026):** Hoàn thiện giám sát CloudWatch/SNS/CloudTrail, bổ sung stack `realtime` tùy chọn (ECS Fargate + ALB từ 23/11), kiểm thử tích hợp end-to-end, đối chiếu chi phí thực tế trên AWS Cost Explorer, hoàn tất tài liệu và demo báo cáo cuối kỳ.

---

### 6. Ước tính ngân sách & Kiểm soát chi phí

Đơn giá bên dưới tính theo USD (on-demand) tại khu vực **Asia Pacific (Singapore)** (WAF cho CloudFront áp dụng biểu phí toàn cầu), đã đối chiếu với **AWS Cost Explorer** thực tế của dự án trong tháng 11/2026.

#### Giả định quy mô trình diễn (mỗi tháng)
- Người dùng hoạt động: khoảng 200 sinh viên · Yêu cầu API: khoảng 10.000–50.000 · Ảnh tải lên: khoảng 2.000 ảnh (ảnh gốc + 2 bản WebP, khoảng 1 GB) · Băng thông CloudFront: `< 10 GB` · Log CloudWatch (lưu 14 ngày): `< 1 GB`.

#### Chi phí cơ bản hằng tháng trên AWS

| Dịch vụ | Cấu hình | Đơn giá | Ước tính/tháng |
| --- | --- | --- | ---: |
| AWS WAF | 1 Web ACL + 4 quy tắc | $5/Web ACL + $1/quy tắc + $0,60/triệu req | **\~$9,00** |
| AWS Lambda | API & ImageProcessor (1.024 MB) | Miễn phí 1M req & 400.000 GB-giây/tháng | \~$0,00 |
| Amazon API Gateway | HTTP API | \~$1,33/triệu req | \~$0,01–0,07 |
| Amazon S3 | Bucket ảnh, giữ phiên bản cũ 30 ngày | $0,025/GB-tháng; $0,005/1.000 PUT | \~$0,05–0,10 |
| Amazon CloudFront | CDN ảnh & định tuyến API (`PriceClass_200`) | Miễn phí 1 TB & 10M req/tháng | $0,00 |
| SQS, SNS, CloudWatch | DLQ, cảnh báo email, log 14 ngày, alarm | Trong mức miễn phí | $0,00 |
| SSM Parameter Store, KMS | `SecureString` standard, AWS managed key | Miễn phí | $0,00 |
| ECR, CodeBuild | Lưu image API, build ARM theo phút | $0,10/GB-tháng; tính theo phút build | < $0,10 |
| IAM, CloudFormation, Budgets | Role, SAM stacks & 1 ngân sách | Miễn phí | $0,00 |
| **Tổng chi phí cơ bản** | | | **\~$9,5/tháng** |

#### Stack realtime tùy chọn & Nền tảng ngoài AWS

| Thành phần | Cấu hình / Gói | Mỗi ngày | Mỗi tháng (24/7) | Ghi chú |
| --- | --- | ---: | ---: | --- |
| Application Load Balancer | 1 ALB, LCU rất thấp | \~$0,60 | \~$18,40 | Gỡ bỏ sau khi demo |
| AWS Fargate | 1 task ARM64 (0,25 vCPU / 0,5 GB) | \~$0,30 | \~$9,00 | Chỉ đặt `DesiredCount=0` vẫn tốn ALB & IPv4 |
| Địa chỉ IPv4 công khai | 2 của ALB + 1 của task ($0,005/giờ/IP) | \~$0,36 | \~$10,95 | Nên teardown toàn bộ stack khi không dùng |
| **Tổng stack realtime** | | **\~$1,26** | **\~$38,40** | Khoảng $6,3/tháng nếu bật 5 ngày demo/tháng |
| Vercel (`Hobby`) | Host Next.js static export | — | **$0** | Phi thương mại |
| Supabase (`Free`) | PostgreSQL Singapore (500 MB) | — | **$0** | Tự tạm dừng sau 7 ngày không truy cập; sao lưu bằng `pg_dump` |
| GitHub Actions (`Free`) | CI/CD backend | — | **$0** | Hạn mức 2.000 phút/tháng cho repo private |

#### Chi phí thực tế ghi nhận (AWS Credit)
- **Tháng 10/2026:** khoảng **$0,07** (thử nghiệm ban đầu EC2, RDS trên Console — trừ vào Credit).
- **01–28/11/2026:** khoảng **$11,69** (Stack realtime từ 23/11: ELB $3,35, IPv4 công khai $2,14, Fargate $1,64; AWS WAF từ 17/11: $3,45; thao tác nhận credit RDS/EC2 một lần: $0,95 — trừ vào Credit). Mức thực tế khoảng $0,30/ngày khi chỉ chạy WAF và $1,56/ngày khi bật kèm realtime, khớp sát ước tính và chưa phát sinh thanh toán qua thẻ.

#### Sáu nhóm biện pháp kiểm soát chi phí
1. **Giám sát & cảnh báo:** AWS Budgets (`AWS-FreeTier-Budget` $10/tháng, kết hợp ngưỡng 50%/80% của $170 credit), Cost Anomaly Detection (`Default-Services-Monitor`), Cost Explorer (`RECORD_TYPE = Usage`), cost allocation tags (`Project=StudentMarket`, `Environment=dev`) và CloudWatch Alarms → SNS.
2. **Kiến trúc tối ưu chi phí:** Không dùng NAT Gateway (khoảng $32/tháng), RDS hay EC2 trong cấu hình mặc định; dùng HTTP API (rẻ hơn REST API khoảng 70%); SSM `SecureString` thay Secrets Manager ($0,40/secret/tháng); Vercel + Supabase thay Amplify/RDS.
3. **Giới hạn lưu lượng:** WAF rate limit (500 req/5 phút/IP), API Gateway throttling (20 req/s, burst 50), chặn bypass bằng `X-Origin-Verify`, giới hạn kích thước ảnh 10 MB / 8 ảnh/tin, tin nhắn SignalR tối đa 64 KB / 1.000 ký tự.
4. **Vòng đời dữ liệu & nhật ký:** Xóa `raw/` sau 7 ngày (`RawRetentionDays=7`), phiên bản cũ S3 sau 30 ngày, hủy multipart sau 7 ngày, log CloudWatch 14 ngày, giữ tối đa 5 image ECR, tắt S3 audit/detailed metrics ở `dev`.
5. **Bật/tắt stack realtime theo nhu cầu:** Bật trước buổi demo qua `.\Production\deploy.ps1 -Only realtime` (khoảng 8–10 phút) và gỡ ngay sau đó bằng `.\Production\teardown.ps1 -Only realtime` (lúc tắt, chat tự fallback về REST). Có thể cân nhắc gói CloudFront flat-rate Free (`SubscribeFreePlan`) nếu tài khoản đủ điều kiện để giảm thêm khoảng $9/tháng phí WAF.
6. **Quy trình nhóm:** Phát triển hằng ngày trên LocalStack + Docker; duy trì duy nhất môi trường `dev`; chỉ CI/CD khi push lên `main`; chạy migration thủ công (`SkipDatabaseSeed=true`); kiểm tra Cost Explorer hằng tuần và dọn sạch stack bằng `sam delete` khi kết thúc dự án.

---

### 7. Đánh giá rủi ro

| Rủi ro | Mức độ / Xác suất | Chiến lược giảm thiểu & Dự phòng |
| --- | --- | --- |
| Quên tắt stack realtime (ALB + Fargate + IPv4) hoặc chỉ đặt `DesiredCount=0` gây hao credit (khoảng $0,96–$1,26/ngày) | Cao / Trung bình | Dùng `teardown.ps1 -Only realtime` ngay sau demo; theo dõi AWS Budgets ($10/tháng) & Cost Anomaly Detection hằng tuần |
| Spam API hoặc upload ảnh kích thước lớn làm tăng đột biến lượt gọi Lambda và lưu trữ S3 | Trung bình / Trung bình | Siết rate limit ở AWS WAF + API Gateway throttling (`429`); khóa truy cập thẳng API Gateway bằng `X-Origin-Verify`; giới hạn presigned POST 10 MB và từ chối file quá cỡ tại `ImageProcessor` |
| Giới hạn Supabase Free (500 MB, tạm dừng sau 7 ngày idle, không có point-in-time backup) | Trung bình / Thấp | Sao lưu định kỳ bằng `pg_dump`; kết nối qua transaction pooler; kiến trúc sẵn sàng chuyển sang Amazon RDS (`db.t4g.micro`) chỉ bằng cách đổi connection string |
| Drift cấu hình hoặc lộ khóa truy cập | Cao / Thấp | Quản lý toàn bộ bằng SAM/CloudFormation; dùng GitHub OIDC thay vì access key; lưu bí mật trong SSM `SecureString` và ghi log audit qua CloudTrail |

---

### 8. Kết quả kỳ vọng & Hướng mở rộng

#### Kết quả đạt được
- Hoàn thiện nền tảng **Student Flea Market** vận hành ổn định, bảo mật đa lớp từ Edge (CloudFront + WAF) đến Lambda/S3/Database và tự động hóa triển khai qua 6 stack SAM + GitHub Actions OIDC.
- Giữ chi phí toàn bộ dự án trong phạm vi **$170 AWS Credit** với số liệu đối chiếu minh bạch từ Cost Explorer.

#### Các hạng mục mở rộng tùy chọn (chưa kích hoạt mặc định)

| Hạng mục | Mô tả | Chi phí bổ sung (ước tính) |
| --- | --- | --- |
| Kiểm duyệt ảnh bằng AI | Dùng Amazon Rekognition phát hiện nội dung nhạy cảm trước khi duyệt tin | \~$1 / 1.000 ảnh |
| Gợi ý danh mục & thẻ | Dùng mô hình nhỏ trên Amazon Bedrock gợi ý danh mục từ tiêu đề/mô tả | Vài cent / 1.000 tin |
| Frontend trên AWS Amplify | Phương án dự phòng nếu cần host 100% trên AWS | \~$0–2/tháng |
| Chuyển DB sang Amazon RDS | Dùng `db.t4g.micro` Single-AZ (`20 GB gp3`) khi cần hạ tầng thuần AWS | +$20–28/tháng (24/7), \~$8–12 nếu tắt ngoài giờ |
| Tối ưu Lambda nâng cao | Chuyển `arm64` Graviton (giảm khoảng 20%), bật ReadyToRun, Power Tuning, giảm log retention 7 ngày, đặt reserved concurrency | Giảm chi phí |
| Nâng cấp vận hành & thanh toán | Tự động EF migration trong CI/CD, nâng cấp runtime `.NET 10`, tích hợp cổng thanh toán trực tuyến | $0 (trừ phí cổng thanh toán) |
