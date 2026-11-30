---
title: "Kiểm thử toàn luồng & Giám sát"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

Sau khi triển khai hoàn chỉnh các stack cốt lõi (`media`, `api`, `edge`), frontend (`Vercel`) và stack `realtime` tùy chọn, thực hiện kiểm thử toàn luồng (E2E) từ tính năng người dùng, ranh giới bảo mật đến hệ thống giám sát và chi phí.

---

### 1. Kiểm thử chức năng & Bảo mật Edge từ đầu đến cuối

1. **Luồng Đăng ký, OTP & Hồ sơ:**
   - Mở URL frontend trên Vercel (hoặc `localhost:3000`) và đăng ký tài khoản sinh viên mới.
   - Kiểm tra mã OTP 6 số gửi qua email (nếu bật SMTP) hoặc trong CloudWatch Logs (`Email:LogOnly = true`), xác thực qua `/api/Auth/verify-email` và đăng nhập (`POST /api/Auth/login`).
2. **Xin quyền bán, Đăng tin & Media Pipeline trực tiếp lên S3:**
   - Gửi yêu cầu cấp quyền bán tại `/profile`, duyệt quyền bằng tài khoản Moderator/Admin rồi tạo tin đăng kèm ảnh.
   - Mở **DevTools → Network**, xác nhận trình duyệt gửi `POST` trực tiếp tới `https://<MediaBucketName>.s3.ap-southeast-1.amazonaws.com` (presigned POST — không qua Lambda API), sau đó hiển thị ảnh trên trang sản phẩm từ `https://<CloudFrontBaseUrl>/processed/items/.../thumbnail.webp` (`HTTP 200`).
3. **Kiểm thử ranh giới WAF & Origin-Verify:**
   - `GET <CloudFrontBaseUrl>/api/Items/search` → trả về **`200`**.
   - `GET <ApiBaseUrl>/api/Items/search` (gọi tắt thẳng API Gateway) → bị chặn **`403`** (`{"code":"ORIGIN_NOT_ALLOWED"}`).
   - `GET <CloudFrontBaseUrl>/api/Items/search?q=%3Cscript%3Ealert(1)%3C%2Fscript%3E` → bị AWS WAF chặn **`403`** ngay tại edge.
   - `GET <CloudFrontBaseUrl>/raw/...` → bị chặn **`403`** do CloudFront OAC chỉ mở `processed/*`.
4. **Kiểm thử Chat Realtime (`SignalR`) & Cơ chế Fallback REST:**
   - Khi đang bật stack `realtime` (Mục 5.6), mở `/chat` và kiểm tra **DevTools → Network → WS** thấy kết nối `wss://<CloudFrontBaseUrl>/hubs/chat?access_token=...` đạt **`101 Switching Protocols`**, truyền tin nhắn và thẻ trạng thái đơn hàng tức thời.
   - Sau khi tắt `realtime`, tải lại `/chat` để xác nhận chức năng chat vẫn hoạt động bình thường qua REST API trên Lambda.

---

### 2. Kiểm tra CloudWatch Alarms & Cảnh báo SNS

Cả hai stack `student-market-dev-media` và `student-market-dev` đều đẩy cảnh báo về cùng một SNS Topic:

| Nguồn Alarm | Chỉ số theo dõi |
| --- | --- |
| Lambda API | Số lỗi invocation (`Errors`) |
| Lambda ImageProcessor | Lỗi (`Errors`), bị giới hạn (`Throttles`) và độ trễ p99 |
| Hàng đợi lỗi SQS | Số lượng message chờ xử lý (event ảnh thất bại) |

Kiểm tra danh sách alarm và thử nghiệm luồng gửi email SNS:

```powershell
aws cloudwatch describe-alarms --profile student-market --region ap-southeast-1 `
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue}" --output table

# Tạm thời chuyển 1 alarm sang ALARM để kiểm tra email cảnh báo
aws cloudwatch set-alarm-state --alarm-name "<ten-alarm>" --state-value ALARM `
  --state-reason "workshop test" --profile student-market --region ap-southeast-1
```

> **Kiểm tra trên Console:** Mở **CloudWatch → Alarms → All alarms** để xác nhận trạng thái alarm trở về `OK` sau khi test.

---

### 3. Truy vấn lỗi với CloudWatch Logs Insights

Các Log Group giới hạn lưu trữ 14 ngày (`LogRetentionDays=14`). Vào **CloudWatch → Logs Insights**, chọn `/aws/lambda/<ApiFunctionName>` và chạy câu truy vấn lọc lỗi:

```text
fields @timestamp, @message
| filter @message like /error|Error|ERROR/
| sort @timestamp desc
| limit 20
```

---

### 4. CloudTrail, IAM Access Analyzer & Cost Explorer

1. **AWS CloudTrail:** Do đã bật `EnableAuditLogging=true`, mọi management event trên tất cả Region và S3 data event đều được ghi nhận. Mở **CloudTrail → Event history**, lọc `Event source = cloudformation.amazonaws.com` để xem lịch sử triển khai.
2. **IAM Access Analyzer:** Mở **IAM → Access analyzer (`student-market-dev-account`)** và xác nhận **không** có finding chia sẻ công khai bất thường — media bucket tuyệt đối không được xuất hiện ở trạng thái public.
3. **AWS Cost Explorer:** Mở **Billing and Cost Management → Cost Explorer**, lọc `RECORD_TYPE = Usage`, nhóm theo **Service** và đối chiếu với AWS Budget `$10,00`. Khi đã tắt stack `realtime`, AWS WAF là khoản chi phí duy nhất đáng kể.

<!-- Placeholder: chèn ảnh chụp Network E2E (WebP / WS 101), CloudWatch Alarms/Logs Insights, IAM Access Analyzer và Cost Explorer tại static/images/5-Workshop/5.8-End-to-end-testing/ -->
