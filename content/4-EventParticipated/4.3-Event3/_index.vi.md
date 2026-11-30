---
title: "Event 3"
date: 2026-09-26
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# KICKOFF FCAJ BUILDRATHON 2026 – Chuyên đề: The Thinking Behind Building the Bot

### Mục Đích Sự Kiện

**AWS First Cloud AI Journey – KICKOFF FCAJ BUILDRATHON 2026 (Chuyên đề: *The Thinking Behind Building the Bot*)** diễn ra vào **09:00 – 12:00, Thứ Bảy ngày 26/09/2026** tại **Văn phòng AWS Việt Nam, Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh**, do **Amazon Web Services (AWS) Việt Nam** phối hợp cùng **CMC Global** tổ chức. Sự kiện mang đến bức tranh toàn cảnh về hành trình phát triển của AWS tại Việt Nam, nhu cầu tuyển dụng Cloud & AI thực tế và tư duy kỹ thuật đằng sau việc xây dựng chatbot AI ở môi trường sản xuất.

### Danh Sách Diễn Giả

- **Anh Nguyễn Gia Hưng** – Đại diện AWS Vietnam
- **Các chuyên gia giải pháp kỹ thuật** – CMC Global

### Nội Dung Nổi Bật

#### Hành Trình Đầu Tư Của AWS Tại Việt Nam (2015 – 2026)
Qua phần trình bày *"Our history of investment in Vietnam"*, AWS khẳng định chiến lược phát triển bền vững dựa trên 3 trụ cột: **Hạ tầng (Infrastructure)**, **Khách hàng doanh nghiệp** và **Phát triển nhân tài (Local Talent & Future Skills)**:
- **Giai đoạn 2015 – 2018:** Đón khách hàng doanh nghiệp đầu tiên lên Cloud (2015), hãng hàng không nội địa (2016), cơ quan truyền thông (2017); thành lập pháp nhân tại TP.HCM (2017); vượt mốc 500 khách hàng hoạt động và hợp tác ngân hàng số đầu tiên (2018).
- **Giai đoạn 2019 – 2021:** Mở văn phòng Hà Nội (2019), ra mắt hỗ trợ tiếng Việt trên Amazon Translate; vượt 4.000 khách hàng vào cuối 2020 cùng thỏa thuận đa năm với VIB; triển khai đào tạo/chứng chỉ nội địa và khởi xướng cộng đồng **First Cloud Journey / AWS Study Group** (2021).
- **Giai đoạn 2022 – 2026:** Mở rộng bộ phận AWS Professional Services, ra mắt **AWS Outposts** (2022), **AWS Edge** (2023), triển khai **AWS Local Zones** (2024 – 2026) và đẩy mạnh các dịch vụ Generative AI như **Amazon Bedrock**, **Kiro**, **Quicksuite**.

#### Nhu Cầu Tuyển Dụng Thực Tế (Jobs on Market)
Số liệu thị trường cho thấy sự dịch chuyển mạnh sang mô hình Cloud-native và AI-driven:

| Vị trí trọng điểm | Doanh nghiệp tiêu biểu | Yêu cầu kỹ năng & Mức đãi ngộ |
| --- | --- | --- |
| Dev(Sec)Ops Engineer | TymeX / tymo | Nền tảng Cloud AWS, tự động hóa CI/CD |
| Database Administrator | Katalon | Quản trị PostgreSQL trên nền tảng AWS, môi trường Agile |
| Sr. Fullstack Java Engineer | CoderPush | Tích hợp ReactJS/AWS (mức lương 3.000 – 4.000 USD) |
| Cloud Engineering Manager | Ngân hàng TMCP Á Châu (ACB) | Quản lý và vận hành toàn diện hạ tầng Cloud doanh nghiệp |

- Đối tác **CMC Global** cũng giới thiệu chương trình **Fresher Techie 26 (Squad 04)** với khẩu hiệu *"START IT RIGHT – Khởi đầu đúng để đi xa hơn"*, mở hơn 60 chỉ tiêu đào tạo có trợ cấp và tuyển dụng tại Hà Nội, Đà Nẵng và TP.HCM.

#### Tư Duy Xây Dựng Chatbot Thông Minh (*The Thinking Behind Building the Bot*)
- **Xác định rõ phạm vi bài toán:** Chatbot ra đời để hỗ trợ tối ưu quy trình nghiệp vụ thay vì thay thế hoàn toàn con người; cần vạch rõ ranh giới giữa phần xử lý tự động và ngưỡng chuyển giao thủ công.
- **Quản trị ngữ cảnh và Prompting:** Chất lượng đầu ra tỉ lệ thuận với độ chính xác của ngữ cảnh đầu vào; ngữ cảnh đầy đủ và prompt có cấu trúc giúp giảm hiện tượng ảo giác (hallucination).
- **Kiểm định và đánh giá độc lập:** Không tiếp nhận thụ động kết quả từ AI mà phải có cơ chế đánh giá chéo dựa trên kiến thức nền tảng trước khi đưa tới người dùng cuối.

#### Ghi Nhận Thực Tế Từ Source Code Chatbot Của CMC Global
- **Kiến trúc phân lớp chuẩn mực:** Tách biệt mạch lạc giữa tầng tiếp nhận truy vấn (Intent Classification), tầng truy xuất ngữ cảnh (RAG / Retrieval Engine) và tầng gọi Cloud LLM API.
- **Quản lý trạng thái phiên (Session State) & Tối ưu Token:** Kết hợp lịch sử hội thoại dạng cửa sổ trượt (sliding window) và nén ngữ cảnh để giữ mạch trò chuyện mà vẫn kiểm soát tốt chi phí token API.
- **Cơ chế dự phòng (Fallback) & Xử lý ngoại lệ:** Lọc chặt các truy vấn ngoài phạm vi (out-of-scope) và xử lý an toàn khi mô hình phản hồi chậm hoặc vượt ngưỡng timeout.

### Những Gì Học Được

#### Tư Duy Đầu Tư Cho Bản Thân
- Thông điệp ấn tượng từ anh **Nguyễn Gia Hưng**: *“Nếu bạn tiếc tiền đầu tư cho bản thân thì sếp sẽ tiếc tiền đầu tư cho bạn.”*
- Trước tốc độ thay đổi nhanh của Cloud và Generative AI, đầu tư nghiêm túc cho việc tự học, làm lab thực tế và thi chứng chỉ AWS quốc tế là nền tảng vững chắc nhất để đảm nhận những bài toán có giá trị cao.

#### Tư Duy Làm Chủ Công Nghệ
- AI không trực tiếp thay thế lập trình viên, mà sẽ thay thế những người không chịu cập nhật tư duy làm việc. Kỹ sư hiện đại cần nắm chắc kiến trúc Cloud để tích hợp AI một cách an toàn và có kiểm soát.

### Ứng Dụng Vào Công Việc

- **Chuẩn hóa quy trình làm việc cùng AI:** Áp dụng quy trình 3 bước: *Làm rõ yêu cầu → Thiết kế ngữ cảnh có cấu trúc → Kiểm chứng độc lập mã nguồn và kết quả*.
- **Nâng cấp kỹ năng Cloud-Native & GenAI:** Hoàn thành các bài lab chuyên sâu trong lộ trình *First Cloud Journey* và tìm hiểu mô hình triển khai Generative AI với **Amazon Bedrock**.
- **Áp dụng best practices từ CMC Global:** Đưa tư duy tách tầng, kiểm soát ngân sách token và cơ chế fallback/timeout vào các dự án backend cá nhân.
- **Mục tiêu chứng chỉ:** Xây dựng lộ trình ôn luyện và thi chứng chỉ **AWS Certified Solutions Architect – Associate**.

### Trải nghiệm trong event

Tham dự buổi **KICKOFF FCAJ BUILDRATHON 2026** (*The Thinking Behind Building the Bot*) tại Văn phòng AWS Việt Nam là bước khởi đầu rõ nét cho hành trình thực tập và Buildrathon — kết nối giữa góc nhìn thị trường tuyển dụng với kinh nghiệm thiết kế hệ thống AI thực tế.

#### Gắn kết nhu cầu thị trường với lộ trình học
- Theo dõi hành trình 11 năm của AWS tại Việt Nam và các vị trí tuyển dụng thực tế (DevSecOps, Cloud Engineering, PostgreSQL trên AWS) giúp mình định hình rõ hơn những kỹ năng cần ưu tiên rèn luyện.

#### Tiếp cận góc nhìn kỹ thuật từ mã nguồn thực tế
- Được xem cách đội ngũ kỹ sư CMC Global tổ chức Intent Classification, RAG Retrieval, sliding-window token và fallback out-of-scope giúp việc xây dựng chatbot AI trở nên bài bản, rõ ràng và kiểm soát được chi phí vận hành.

#### Bài học rút ra
- Chủ động đầu tư vào kiến thức nền tảng Cloud và thực hành lab bài bản chính là chìa khóa để làm chủ công cụ AI và tự thẩm định được chất lượng hệ thống mình xây dựng.

#### Một số hình ảnh khi tham gia sự kiện

<div style="display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px; align-items: start; margin: 1.5rem 0;">
  <img src="/images/4-EventParticipated/4.3-Event3/1795918491282_192939739005777189_4149877939920958495_0950ce66a246f35b34dc6603483b35cf.jpg" alt="Phiên mở đầu AWS First Cloud AI Journey tại Văn phòng AWS Việt Nam" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
  <img src="/images/4-EventParticipated/4.3-Event3/1795918491316_192939739005777189_4149877939920958495_434ebbdfc9fc763655175ed52d3453e3.jpg" alt="Slide hành trình đầu tư của AWS tại Việt Nam (2015–2026)" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
  <img src="/images/4-EventParticipated/4.3-Event3/1795918491336_192939739005777189_4149877939920958495_ac93345890714bcb52ba7009032e1be0.jpg" alt="Giới thiệu chương trình Fresher Techie 26 Squad 04 của CMC Global" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
  <img src="/images/4-EventParticipated/4.3-Event3/1795918491351_192939739005777189_4149877939920958495_ddc395de82b0f0db690ccd0c372c0458.jpg" alt="Phân tích mã nguồn hệ thống chatbot thực tế từ đội ngũ CMC Global" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
</div>

> Tổng thể, buổi kickoff đã mang lại cả góc nhìn thực tế về thị trường Cloud & AI tại Việt Nam lẫn những nguyên tắc kỹ thuật cốt lõi để xây dựng hệ thống AI đáng tin cậy trên AWS.
