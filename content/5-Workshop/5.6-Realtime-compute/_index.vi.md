---
title: "Xử lý Realtime tùy chọn (ECS Fargate & ALB)"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

**Student Flea Market** hỗ trợ hai chế độ chat trên cùng một mã nguồn ASP.NET Core 8:
1. **Mặc định (Serverless):** Giao tiếp qua REST API trên AWS Lambda — chi phí bằng $0 khi không có người dùng.
2. **Realtime tùy chọn (Chế độ Demo):** Đẩy tin nhắn và thẻ trạng thái đơn hàng tức thời qua **SignalR** (`/hubs/chat`) chạy trên **Amazon ECS Fargate (ARM64)** phía sau **Application Load Balancer (ALB)**, đi qua nhánh `/hubs/*` của CloudFront.

> **Cảnh báo chi phí:** Stack `realtime` tiêu tốn khoảng **$1,26/ngày** ($38,40/tháng nếu bật 24/7 cho ALB + task Fargate + 3 địa chỉ IPv4 công khai). **Chỉ bật ngay trước buổi demo/chấm điểm** và gỡ bỏ ngay sau đó bằng `teardown.ps1 -Only realtime` (lưu ý chỉ đặt `DesiredCount=0` vẫn bị tính phí ALB + IPv4 khoảng $0,96/ngày).

---

### 1. Kiến trúc Container (`Dockerfile` & `ChatHub.cs`)

Trong `student-flea-market-be`:
- File `Dockerfile` sử dụng multi-stage build `.NET 8 SDK` (`--platform=$BUILDPLATFORM`) để biên dịch chéo sang `linux/arm64` mà không cần giả lập QEMU.
- Container mở cổng `8080` (`ASPNETCORE_HTTP_PORTS=8080`) và chạy bằng user không phải root (`USER app`).
- `ChatHub` phục vụ tại `/hubs/chat?access_token=<jwt>` (trích JWT từ query string qua `JwtBearerEvents.OnMessageReceived` do trình duyệt không truyền được header `Authorization` khi bắt tay WebSocket), kiểm tra trạng thái cấm tài khoản ngay trong `OnConnectedAsync` và phát sự kiện `ReceiveMessage`, `MessageRead`, `NotifyUnreadCount`.

---

### 2. Build Stack (`build.yaml`: Amazon ECR & CodeBuild ARM64)

Stack tùy chọn `student-market-dev-build` khởi tạo kho chứa **Amazon ECR** và dự án **AWS CodeBuild ARM64** để build image trực tiếp trên AWS (hoặc build local bằng Docker `buildx`):

```powershell
# Kiểm tra build image ARM64 cục bộ (tùy chọn)
cd student-flea-market-be
docker buildx build --platform linux/arm64 -t student-market-api .
```

Stack `build` gần như tốn **$0**, vì vậy nhóm giữ lại sẵn để các lần bật stack `realtime` trước khi demo diễn ra nhanh hơn.

---

### 3. Bật / Tắt Stack Realtime (`realtime.yaml`) khi trình diễn

1. **Bật stack (mất khoảng 8–10 phút):** Khởi tạo ALB + 1 task ECS Fargate ARM64 (`0,25 vCPU / 0,5 GB`) nạp cùng bộ secret SSM `/student-market/dev/api` và gắn vào route `/hubs/*` trên CloudFront kèm `X-Origin-Verify`:

```powershell
.\Production\deploy.ps1 -Only realtime
```

2. **Kiểm tra trên AWS Management Console:**
   - Mở **ECS → Clusters → Services** xác nhận task ARM64 đạt trạng thái `RUNNING`.
   - Mở **EC2 → Load Balancers / Target Groups** kiểm tra target cổng `8080` ở trạng thái `healthy` và ALB chỉ nhận traffic từ CloudFront.
   - Mở **CloudFront → Behaviors** kiểm tra đường dẫn `/hubs/*` trỏ đúng về ALB origin.

3. **Tắt ngay sau khi demo kết thúc:**

```powershell
.\Production\teardown.ps1 -Only realtime
```

Sau khi gỡ stack, frontend tự động phát hiện WebSocket không khả dụng và chuyển mượt sang chế độ REST trên Lambda.

<!-- Placeholder: chèn ảnh chụp ECS Fargate Service, ALB Target Group Healthy và CloudFront behavior /hubs/* tại static/images/5-Workshop/5.6-Realtime-compute/ -->
