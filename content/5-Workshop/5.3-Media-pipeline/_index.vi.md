---
title: "Pipeline ảnh & Lưu trữ"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

**Media Stack** (`student-market-dev-media`) được triển khai đầu tiên vì stack API sẽ import các giá trị output xuất ra từ stack này (`MediaBucketName`, `CloudFrontUrl`, `AlertTopicArn`).

### Cơ chế hoạt động của Pipeline ảnh

1. **Cấp Presigned POST Policy:** API kiểm tra quyền người bán, định dạng MIME (`JPEG`/`PNG`/`WebP`), số lượng ảnh (tối đa 8 ảnh/tin) và dung lượng (tối đa 10 MB), rồi trả về **presigned S3 POST policy** hiệu lực 10 phút gắn chặt vào key `raw/users/{userId}/items/{itemId}/{uploadId}.{ext}`.
2. **Upload trực tiếp từ trình duyệt:** Trình duyệt đẩy file thẳng lên S3 bucket riêng tư — dữ liệu ảnh hoàn toàn không đi qua API Gateway hay Lambda API.
3. **Chuyển đổi theo sự kiện:** Sự kiện `s3:ObjectCreated` tại `raw/` kích hoạt **Lambda `StudentFleaMarket.ImageProcessor`** (Magick.NET), tạo hai bản `large.webp` (chiều rộng tối đa 1600px) và `thumbnail.webp` (480px, chất lượng WebP 82) trong `processed/`.
4. **Phân phối qua CloudFront OAC & Vòng đời S3:** **Amazon CloudFront** (`PriceClass_200`) chỉ được phép đọc prefix `processed/*` thông qua **Origin Access Control (OAC)**; thư mục `raw/` giữ riêng tư hoàn toàn và tự động xóa sau 7 ngày (`RawRetentionDays=7`).
5. **Cô lập lỗi:** Sau hai lần retry thất bại (ví dụ file giả mạo/hỏng hoặc vượt quá 10 MB / 40 triệu pixel), sự kiện được đẩy sang hàng đợi lỗi **Amazon SQS** (có mã hóa) và kích hoạt CloudWatch Alarm → SNS email.

### Các bước thực hiện

1. [Triển khai Media Stack](5.3.1-deploy-media-stack/)
2. [Kiểm thử Pipeline xử lý ảnh](5.3.2-test-pipeline/)
