---
title: "Event 2"
date: 2026-10-26
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Smart Plushies for Children

### Mục Đích Sự Kiện

**Smart Plushies for Children** (diễn ra vào **1:30 PM – 3:30 PM, Thứ Hai ngày 26/10/2026** tại **EC2 Tầng 36, tòa nhà Bitexco, TP. Hồ Chí Minh**) là buổi thực hành công nghệ sáng tạo (STEM / physical computing), hướng dẫn biến những chú gấu bông thông thường thành đồ chơi thông minh có khả năng tương tác với trẻ em thông qua bo mạch **BBC micro:bit V2**, công cụ **micro:bit CreateAI** và **Microsoft MakeCode**.

### Nội Dung Nổi Bật

#### Thiết Lập Phần Cứng & Nền Tảng (BBC micro:bit V2)
- Tìm hiểu các thành phần tích hợp sẵn trên **BBC micro:bit V2** rất phù hợp để gắn vào gấu bông mà không cần đi dây phức tạp: **loa phát âm thanh (speaker)**, **logo cảm ứng điện dung**, **cảm biến gia tốc (accelerometer)**, **micro thu âm** và **ma trận LED 5×5**, cấp nguồn qua cáp USB khi thử nghiệm hoặc hộp pin rời khi đặt vào trong thú bông.
- Tiếp cận công cụ **micro:bit CreateAI** (`createai.microbit.org`) để thu thập dữ liệu gia tốc theo từng cử chỉ (`Petting`, `Tapping`, `Resting`) và huấn luyện mô hình nhận diện chuyển động, kết hợp cùng **Microsoft MakeCode** (Blocks / JavaScript).

#### Lập Trình Tương Tác Cho Gấu Bông Thông Minh
- Viết logic xử lý bằng MakeCode JavaScript để chú gấu phản hồi tự nhiên với từng hành động tương tác:
  - **Xoa đầu (Petting):** Khi chạm vào logo cảm ứng vàng (`input.onLogoEvent(TouchButtonEvent.Touched)`), màn hình LED hiện mặt cười và phát tiếng cười khúc khích (`giggle`).
  - **Gõ đầu (Tapping):** Khi cảm biến gia tốc nhận lực chấn động `3g` (`input.onGesture(Gesture.ThreeG)`), màn hình hiện mặt buồn và phát tiếng kêu `sad`.
  - **Chào bằng giọng nói ("Hello!"):** Khi micro nghe thấy âm thanh lớn (`input.onSound(DetectedSound.Loud)`), đèn LED hiện chữ `"HI"` và phát tiếng chào `hello`.

#### Gỡ Lỗi Thực Tế & Tinh Chỉnh Cảm Biến
- **Quy trình nạp code `.hex` xuống mạch:** Nhận biết việc bấm **Download** trên MakeCode mới chỉ tải file `.hex` về máy; cần kết nối trực tiếp qua **WebUSB** (`Connect device`) hoặc kéo thả file `.hex` vào ổ đĩa `MICROBIT` và đợi đèn vàng phía sau nháy xong thì mạch mới chạy code mới.
- **Xử lý vòng lặp tự phát âm thanh (Mic–Speaker Feedback Loop):** Do loa và micro trên micro:bit V2 đặt sát cạnh nhau, mạch ban đầu tự nghe lại tiếng kêu của chính mình và lặp vô tận. Đã khắc phục bằng cách thêm biến cờ `isBusy` kèm khoảng nghỉ `basic.pause(...)` sau khi phát âm thanh và nâng ngưỡng `input.setSoundThreshold(SoundThreshold.Loud, 160)` để lọc tạp âm phòng.

### Những Gì Học Được

#### Cảm Biến Nhúng & Tư Duy Edge AI Cơ Bản
- **Chọn đúng cảm biến cho từng hành vi:** Kết hợp cảm ứng điện dung cho thao tác vuốt nhẹ, gia tốc kế cho lực gõ và ngưỡng âm thanh cho tương tác giọng nói giúp trải nghiệm mượt mà và chính xác hơn.
- **So sánh Rule-based vs ML:** Qua việc thử cả **micro:bit CreateAI** và lập trình sự kiện trực tiếp trên MakeCode, hiểu rõ khi nào chỉ cần ngưỡng cảm biến đơn giản và khi nào mô hình Machine Learning giúp phân biệt cử chỉ linh hoạt hơn.

#### Tư Duy Debug Phần Cứng Thực Tế
- **Yếu tố vật lý ảnh hưởng trực tiếp tới code:** Chạy trên mạch thật phát sinh những tình huống trình mô phỏng không thấy như phản hồi âm thanh giữa loa và micro, tiếng ồn môi trường hay vị trí đặt mạch dưới lớp vải để cảm ứng vẫn nhạy.
- **Dùng state guard tránh chồng chéo sự kiện:** Việc đặt cờ `isBusy` và thời gian nghỉ ngắn giúp các sự kiện cảm biến không kích hoạt đè lên nhau.

### Ứng Dụng Vào Công Việc

- **Tư duy lập trình hướng sự kiện (Event-driven):** Củng cố cách xử lý sự kiện bất đồng bộ, cơ chế chống lặp/debounce và quản lý trạng thái — áp dụng tương đồng từ vi điều khiển nhúng sang hệ thống backend IoT trên cloud.
- **Hiểu rõ dữ liệu từ thiết bị biên (Edge/IoT):** Nắm được đặc thù lọc nhiễu và hiệu chỉnh cảm biến ở tầng phần cứng giúp thiết kế phần tiếp nhận và xử lý dữ liệu IoT phía backend thực tế hơn.

### Trải nghiệm trong event

Tham gia buổi **Smart Plushies for Children** ngày 26/10/2026 là một trải nghiệm thực hành rất thú vị bên cạnh các bài lab cloud thường ngày — kết hợp giữa lắp ghép phần cứng, thử nghiệm nhanh và xử lý lỗi ngay tại chỗ.

#### Trực tiếp làm việc với micro:bit V2
- Bắt đầu từ một project trống trên MakeCode và nhanh chóng biến chú gấu bông thành sản phẩm tương tác được khi xoa đầu, gõ đầu hay nói chuyện mang lại cảm giác rất trực quan.
- Việc chuyển đổi linh hoạt giữa giao diện **Blocks** và **JavaScript** trên MakeCode giúp thử nghiệm nhanh các tham số cảm biến và sửa lỗi thuận tiện.

#### Khoảnh khắc debug đáng nhớ
- Điểm ấn tượng nhất là lúc tìm ra nguyên nhân gấu bông tự phát tiếng liên tục dù chưa chạm vào — phát hiện ra hiện tượng micro tự thu lại tiếng từ loa sát bên và giải quyết gọn bằng biến `isBusy` cùng ngưỡng âm lượng `160`.

#### Bài học rút ra
- Ngay cả một project nhúng nhỏ cũng cần chú ý kỹ tới môi trường vật lý xung quanh (độ ồn phòng, độ dày lớp vải chỗ đặt cảm ứng và bước nạp firmware `.hex`).
- Kiểm thử sớm trên thiết bị thật giúp phát hiện lỗi thực tế nhanh hơn nhiều so với chỉ chạy thử trên trình mô phỏng.

#### Một số hình ảnh khi tham gia sự kiện

<div style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; align-items: start; margin: 1.5rem 0;">
  <img src="/images/4-EventParticipated/4.2-Event2/1795860457422_192939739005777189_4149877939920958495_c2f1ec099be994b0621857ca63d87970.jpg" alt="Vỏ gấu bông và pin trước khi lắp đặt micro:bit V2 vào bên trong" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
  <img src="/images/4-EventParticipated/4.2-Event2/1795860457383_192939739005777189_4149877939920958495_e6b961e26c8c76eaf80405893473e322.jpg" alt="Chú gấu bông thông minh sau khi hoàn thiện lắp mạch micro:bit V2" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
  <img src="/images/4-EventParticipated/4.2-Event2/1795860457447_192939739005777189_4149877939920958495_ae793874ff44cf7f6bbed406463cf883.jpg" alt="Ảnh chụp kỷ niệm tại buổi Smart Plushies for Children" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
</div>

> Tổng thể, đây là một buổi hoạt động thực hành vui, ý nghĩa và thiết thực, kết nối giữa lập trình phần cứng sáng tạo và tư duy AI/cảm biến đơn giản cho đồ chơi thông minh dành cho trẻ em.
