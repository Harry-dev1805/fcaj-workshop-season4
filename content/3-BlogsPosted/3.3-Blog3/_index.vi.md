---
title: "Blog 3 - Dựng chatbot RAG trên AWS bằng Terraform"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Dựng chatbot RAG trên AWS bằng Terraform: từ sơ đồ đến hạ tầng có thể triển khai lại

> “Bản dev chạy rồi. Giờ dựng thêm prod thì phải cấu hình lại những gì?”

Ở bài trước, mình đã chia sẻ kiến trúc chatbot RAG với S3, Bedrock Knowledge Base, Lambda, API Gateway, Cognito và các thành phần bảo mật, giám sát.

Khi có nhiều dịch vụ kết nối với nhau, việc cấu hình thủ công bắt đầu khó theo dõi: môi trường này có quyền IAM nhưng môi trường kia lại thiếu, một rule vừa được sửa trên console nhưng chưa ai ghi lại.

Bài này mình chuyển kiến trúc đó sang cách quản lý bằng Terraform, kết hợp GitHub Actions để thay đổi hạ tầng được kiểm tra và duyệt trước khi triển khai.

### Sơ đồ kiến trúc

![Sơ đồ kiến trúc dựng chatbot RAG bằng Terraform và GitHub Actions](/images/3-BlogsPosted/terraform-rag.png)

<!-- Placeholder: bổ sung ảnh chụp bài đăng khi người dùng upload -->

### 1. Terraform giúp gì trong bài toán này?

Terraform là một công cụ Infrastructure as Code, cho phép mô tả hạ tầng bằng mã cấu hình: cần tài nguyên nào, chúng có thuộc tính gì và liên kết với nhau ra sao.

Với chatbot RAG, cấu hình có thể bao gồm bucket tài liệu, vector index, Knowledge Base, Lambda, API và các quyền truy cập liên quan.

Khi cần thêm môi trường, đội ngũ có thể tái sử dụng cấu hình chung và truyền vào các giá trị phù hợp. Khi cần thay đổi, `terraform plan` cho biết những tài nguyên dự kiến được tạo, sửa hoặc thay thế để người review kiểm tra trước.

Cấu hình được lưu trong Git nên có thể xem lại lịch sử thay đổi, nội dung đã được duyệt và phiên bản dùng để triển khai.

### 2. Chia kiến trúc thành sáu module

Trong sơ đồ, mình nhóm hạ tầng theo vai trò:

* **`storage`:** S3 lưu tài liệu, S3 Vectors và cấu hình khóa mã hóa.
* **`knowledge-base`:** Bedrock Knowledge Base, data source và IAM role phục vụ truy xuất dữ liệu.
* **`ingestion`:** EventBridge và Lambda khởi động đồng bộ tài liệu.
* **`chat-api`:** API Gateway, Lambda hỏi đáp, Cognito và DynamoDB.
* **`edge`:** CloudFront và AWS WAF.
* **`observability`:** CloudWatch, CloudTrail và AWS Budgets theo nhu cầu giám sát.

Các module truyền thông tin qua input và output. Ví dụ, `storage` cung cấp ARN của vector index để `knowledge-base` sử dụng. Terraform dựa vào các tham chiếu đó để xác định quan hệ phụ thuộc giữa tài nguyên.

Cách chia này giúp xác định nơi cần sửa và phạm vi cần review. Một thay đổi vẫn có thể ảnh hưởng nhiều module, chẳng hạn đổi cấu hình embedding có thể kéo theo thay đổi vector index.

Dev và prod dùng chung module nhưng có cấu hình và state riêng. Ngoài tên tài nguyên, hai môi trường có thể khác về dung lượng, thời hạn lưu log, chính sách bảo vệ dữ liệu và quyền triển khai.

### 3. State: phần cần chuẩn bị trước

Terraform dùng state để theo dõi các tài nguyên mà cấu hình đang quản lý. Khi nhiều người cùng làm việc, nên có nơi lưu state dùng chung và cơ chế khóa để tránh các lần chạy ghi đè lên nhau.

Trong kiến trúc này, state được lưu trên S3, bật versioning, mã hóa và giới hạn quyền truy cập. Backend S3 hỗ trợ khóa state bằng tùy chọn `use_lockfile`.

Bucket và quyền phục vụ backend cần được chuẩn bị trước khi cấu hình ứng dụng sử dụng chúng. Có thể tách phần này vào thư mục `bootstrap` và quản lý state của nó riêng, thay vì gộp với hạ tầng chatbot thường xuyên thay đổi.

State có thể chứa thông tin nhạy cảm. Không đưa state vào Git hoặc chia sẻ như một tệp cấu hình thông thường.

### 4. GitHub Actions triển khai theo luồng nào?

Luồng đề xuất trong sơ đồ là:

1. Developer sửa cấu hình và mở Pull Request.
2. GitHub Actions kiểm tra định dạng bằng `fmt`, kiểm tra cấu hình bằng `validate` và tạo `plan`.
3. Người review đọc phần thay đổi, đặc biệt là các tài nguyên sẽ bị xóa hoặc thay thế.
4. Sau khi merge vào `main`, pipeline triển khai lên `dev` theo cấu hình đã đặt.
5. Khi đưa lên `prod`, pipeline chờ phê duyệt qua GitHub Environment đã cấu hình người duyệt và điều kiện triển khai.

Để truy cập AWS, GitHub Actions dùng **OIDC** để nhận thông tin xác thực tạm thời, thay cho việc lưu access key dài hạn trong repository.

Trust policy của IAM role cần giới hạn đúng repository và nhánh hoặc environment được phép. Đồng thời, chỉ cấp quyền AWS cho những workflow và nguồn mã đã được xác định là đáng tin cậy.

Nên tách quyền phục vụ `plan` và `apply`. Role chạy `plan` có quyền đọc hạ tầng cùng quyền backend cần thiết, bao gồm thao tác với lock file nếu bật khóa. Role `apply` có quyền thay đổi tài nguyên trong phạm vi được quản lý.

Plan và apply cần tương ứng với cùng phiên bản cấu hình và đúng môi trường. Nếu tạo lại plan trước lúc apply, cần có cơ chế bảo đảm phần thay đổi mới vẫn được review phù hợp.

### 5. Những điểm dễ bỏ sót với hạ tầng RAG

* Tạo Knowledge Base xong chưa có nghĩa là chatbot đã có dữ liệu. Tài liệu vẫn cần được nạp và ingestion job phải hoàn tất thành công.
* Khi nhiều tệp được cập nhật cùng lúc, cần gom sự kiện, xử lý trùng và theo dõi lần đồng bộ tiếp theo. Nếu job đang chạy, không nên bỏ qua mọi sự kiện mới rồi mặc định rằng tất cả thay đổi đã được xử lý.
* Số chiều của vector index phải khớp với cấu hình đầu ra của mô hình embedding. Nên quản lý giá trị này nhất quán và đọc kỹ plan khi thay đổi, vì việc thay thế index có thể đòi hỏi nạp lại dữ liệu.
* Với WAF bảo vệ CloudFront, web ACL và các tài nguyên WAF liên quan phải được tạo tại `us-east-1`. Terraform có thể dùng provider alias cho phần này, dù các dịch vụ chính của chatbot chạy ở Region khác.
* Với tài liệu gốc và dữ liệu cần giữ lâu dài, cần có chính sách bảo vệ, sao lưu và phục hồi. `prevent_destroy` có thể hỗ trợ chặn một số thao tác xóa qua Terraform khi còn được khai báo, nhưng không thay thế các biện pháp bảo vệ dữ liệu khác.
* Cũng nên cố định phiên bản Terraform và provider trong phạm vi đã kiểm thử, lưu dependency lock file và kiểm tra khả năng hỗ trợ dịch vụ tại Region được chọn trước khi triển khai.

### 6. Nếu có người sửa trực tiếp trên console thì sao?

Khi kiểm tra và lập plan, Terraform có thể phát hiện nhiều thay đổi ngoài cấu hình đối với các tài nguyên, thuộc tính mà nó quản lý. Đây thường được gọi là **drift**.

Đội ngũ cần quyết định giữ thay đổi đó và cập nhật lại mã cấu hình, hay đưa hạ tầng về trạng thái mong muốn. Nếu bỏ qua, lần apply sau có thể ghi đè cấu hình vừa được sửa thủ công.

Vì vậy, ngoài pipeline cho Pull Request, có thể bổ sung kiểm tra drift định kỳ và thống nhất cách ghi nhận những thay đổi khẩn cấp trên console.

### 7. Bắt đầu từ đâu?

Mình sẽ bắt đầu ở `dev`: chuẩn bị backend, dựng một phần hạ tầng nhỏ, đọc `plan` và kiểm tra kết quả rồi mới mở rộng sang toàn bộ kiến trúc.

Sau đó thử thêm một môi trường từ cùng bộ module, kiểm tra state đã tách đúng và quyền của pipeline có đúng phạm vi hay chưa. Đây cũng là lúc rà soát các giả định đang gắn cứng với môi trường đầu tiên.

Terraform giúp tái sử dụng cấu hình hạ tầng. Để chatbot hoạt động sau triển khai, vẫn cần quản lý cả mã ứng dụng, dữ liệu nguồn, bước ingestion và cấu hình vận hành.

Khi các phần đó được phối hợp rõ ràng, đội ngũ sẽ dễ dựng thêm môi trường, review thay đổi và bàn giao hệ thống hơn.

Nếu đã dùng Terraform cho dự án thực tế, bạn thấy phần nào khó quản lý nhất: chia module, giữ state hay thiết kế quyền cho pipeline?

---

**Tài liệu tham khảo:**
* HashiCorp — S3 backend: <https://developer.hashicorp.com/terraform/language/backend/s3>
* GitHub Docs — OIDC trong AWS: <https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws>
* AWS Docs — Đồng bộ Knowledge Base: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-direct-ingestion.html>
* AWS Docs — WAF cho CloudFront: <https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works-resources.html>

`#AWS` `#Terraform` `#IaC` `#AmazonBedrock` `#RAG` `#GitHubActions` `#DevOps`
