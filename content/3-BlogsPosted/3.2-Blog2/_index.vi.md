---
title: "Blog 2 - MCP tool cho AI agent doanh nghiệp trên AWS"
date: 2026-11-22
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Kết nối MCP tool cho AI agent doanh nghiệp trên AWS: chọn cách nào?

> “Cho AI tra cứu ngày phép thì được. Nhưng nếu cho AI tạo đơn nghỉ, mở ticket hay hoàn tiền, mình kiểm soát bằng cách nào?”

Ở bài trước, mình đã chia sẻ kiến trúc chatbot RAG để hỏi đáp tài liệu nội bộ. Khi chuyển sang các tác vụ nghiệp vụ, agent cần thêm công cụ để kết nối với hệ thống của công ty.

MCP, viết tắt của Model Context Protocol, cung cấp một giao thức chung để agent sử dụng các công cụ đó.

Đưa vào doanh nghiệp sẽ có thêm vài câu hỏi: API cũ kết nối thế nào? Ai được gọi công cụ nào? Thông tin xác thực nằm ở đâu? Nếu một thao tác sai xảy ra, có truy vết được không?

Trong kiến trúc ở hình, mình tách thành hai lớp: lớp công cụ qua AgentCore Gateway và lớp agent sử dụng mô hình trên Amazon Bedrock.

### Sơ đồ kiến trúc

![Sơ đồ kiến trúc MCP tool cho AI Agent doanh nghiệp trên AWS](/images/3-BlogsPosted/mcp-doanh-nghiep-v2.png)

<!-- Placeholder: bổ sung ảnh chụp bài đăng khi người dùng upload -->

### 1. Lớp công cụ: AgentCore Gateway làm gì?

Gateway cung cấp một điểm truy cập chung cho các công cụ mà agent được phép sử dụng. Tùy hệ thống hiện có, bạn có thể kết nối Lambda, API qua OpenAPI hoặc các MCP server, thay vì xây lại toàn bộ phần nghiệp vụ.

Ví dụ, công ty đã có API tra cứu ngày phép. Bạn giữ hệ thống HR hiện tại và bổ sung lớp tích hợp để agent gọi được chức năng phù hợp.

Có hai chiều xác thực cần phân biệt:

* **Chiều vào:** xác thực bên gọi Gateway, chẳng hạn bằng JWT của người dùng hoặc IAM của ứng dụng.
* **Chiều ra:** xác thực khi Gateway gọi hệ thống đích, sử dụng IAM role hoặc thông tin xác thực được quản lý qua AgentCore Identity, tùy loại target.

Cách tổ chức này giúp quản lý thông tin xác thực tập trung, hạn chế đưa API key vào mã nguồn và prompt.

Gateway còn có thể kết hợp interceptor để xử lý yêu cầu, phản hồi và AgentCore Policy để đánh giá luật phân quyền bằng Cedar trước khi thực thi tool.

### 2. Lớp agent: ba cách kết nối trong sơ đồ

#### Cách A - Tận dụng Bedrock Agents đang có
Nếu doanh nghiệp đã xây dựng agent bằng Bedrock Agents, có thể dùng cơ chế `RETURN_CONTROL` để ứng dụng làm cầu nối sang MCP.

Khi agent cần thực hiện hành động, ứng dụng nhận tên hành động và tham số, gọi MCP tool qua Gateway rồi gửi kết quả lại cho agent.

Cách này phù hợp khi muốn tận dụng cấu hình hiện tại. Đổi lại, ứng dụng phải quản lý MCP client, ánh xạ công cụ và vòng lặp xử lý kết quả.

#### Cách B - Responses API gọi tool phía máy chủ
Với mô hình và cấu hình được hỗ trợ, bạn khai báo Gateway trong danh sách công cụ. Bedrock xử lý việc lấy danh sách, gọi tool và đưa kết quả trở lại mô hình, giúp giảm phần mã điều phối trong ứng dụng.

Trong cách tích hợp dùng IAM được mô tả ở bài này, Gateway nhận danh tính của ứng dụng. Danh tính đó không tự tương đương với từng nhân viên đang sử dụng ứng dụng.

Cấu hình `require_approval` là `“never”` cũng không cung cấp bước người duyệt giữa các lần gọi tool trong luồng này. Vì vậy, mình sẽ ưu tiên tool chỉ đọc hoặc có rủi ro thấp và giới hạn tập tool theo từng nhu cầu sử dụng.

#### Cách C - Tự xây dựng agent trên AgentCore Runtime
Bạn viết agent bằng Strands Agents, LangGraph hoặc framework phù hợp, sử dụng mô hình trên Bedrock rồi triển khai lên AgentCore Runtime.

Agent đóng vai trò MCP client. Với luồng xác thực phù hợp, agent có thể chuyển tiếp token người dùng để Gateway đánh giá quyền theo danh tính cá nhân.

Cách này phù hợp khi cần quy trình nhiều bước, kiểm soát phiên, xử lý lỗi hoặc bổ sung bước phê duyệt. Đội ngũ phát triển cũng cần tự xây dựng và duy trì các phần logic đó.

#### Chọn nhanh theo nhu cầu
* **Đã có Bedrock Agents:** cân nhắc A.
* **Trợ lý đơn giản, công cụ rủi ro thấp, muốn giảm mã điều phối:** cân nhắc B.
* **Cần kiểm soát danh tính và quy trình nghiệp vụ chi tiết:** cân nhắc C.

Các cách trên có thể tái sử dụng lớp công cụ qua Gateway. Khi đổi cách xây dựng agent, vẫn cần rà soát lại xác thực và phân quyền.

### 3. Ví dụ: nhân viên yêu cầu tạo đơn nghỉ phép

Với cách C, luồng xử lý có thể diễn ra như sau:

1. Nhân viên đăng nhập ứng dụng và gửi yêu cầu.
2. Ứng dụng gọi agent, cung cấp thông tin xác thực theo luồng đã cấu hình.
3. Mô hình chọn công cụ tạo đơn nghỉ phép; agent gửi yêu cầu đến Gateway.
4. Gateway xác thực bên gọi và đánh giá các luật phân quyền.
5. Nếu được phép, Gateway gọi hệ thống HR và trả kết quả cho agent.
6. Ứng dụng thông báo kết quả cho nhân viên; log và trace được lưu theo cấu hình giám sát.

Việc tạo đơn và việc phê duyệt đơn cũng cần được phân biệt rõ trong thiết kế công cụ. Agent không nên có thêm quyền chỉ vì người dùng diễn đạt yêu cầu bằng ngôn ngữ tự nhiên.

### 4. Kiểm soát hành động bằng policy

Giả sử doanh nghiệp cho phép tự động hoàn tiền dưới 1.000 USD. AgentCore Policy có thể đánh giá điều kiện về số tiền trước khi cho thực thi tool.

Các yêu cầu vượt hạn mức cần được chuyển sang luồng phê duyệt do ứng dụng thiết kế. Việc bị policy chặn không tự tạo ra một quy trình phê duyệt.

Tương tự, công cụ xem báo cáo lương phải được giới hạn cho đúng nhóm người dùng. Luật dựa trên nhóm trong JWT cần có danh tính người dùng được chuyển đến Gateway và ánh xạ đúng theo cấu hình.

Khi bật chế độ thực thi `ENFORCE`, yêu cầu cần được cho phép bởi luật `permit` phù hợp; luật `forbid` được ưu tiên nếu có xung đột. Có thể dùng `LOG_ONLY` trước để xem kết quả đánh giá mà chưa chặn yêu cầu, rồi kiểm tra các tình huống được phép và bị từ chối trước khi chuyển chế độ.

Guardrails hỗ trợ kiểm soát nội dung; policy và hệ thống nghiệp vụ vẫn phải kiểm tra quyền cùng tham số của hành động.

### 5. Nếu bắt đầu triển khai, mình sẽ làm gì trước?

Mình sẽ chọn một nhóm công cụ chỉ đọc: tra cứu ngày phép, xem đơn hàng hoặc đọc ticket. Sau đó kiểm tra danh tính, quyền truy cập, log và cách xử lý lỗi với một phòng ban.

Khi mở thêm quyền ghi, mỗi công cụ cần có phạm vi rõ ràng. Tạo ticket, xóa dữ liệu và hoàn tiền có mức độ ảnh hưởng khác nhau, nên cần cách kiểm soát phù hợp với từng thao tác.

Những phần cần chốt trước khi mở rộng:

* Công cụ nào được cung cấp cho từng nhóm người dùng hoặc ứng dụng.
* Thông tin xác thực được quản lý ở đâu và có quyền đến mức nào.
* Tham số được kiểm tra tại công cụ và hệ thống nghiệp vụ như thế nào.
* Thao tác nào cần người duyệt, và bước duyệt được thực hiện ở đâu.
* Dữ liệu nhạy cảm nào có thể xuất hiện trong kết quả và log.
* Ai theo dõi lỗi, các yêu cầu bị từ chối và hành vi gọi tool bất thường.

MCP giúp chuẩn hóa kết nối công cụ. Để agent làm việc trong doanh nghiệp, phần danh tính, phân quyền và kiểm soát quy trình vẫn cần được thiết kế cùng với phần kết nối đó.

Nếu chọn một việc cho agent làm trước trong công ty, bạn sẽ chọn tra cứu thông tin, tạo ticket hay xử lý một bước nghiệp vụ?

---

**Tài liệu tham khảo:**  
AWS Docs - Amazon Bedrock AgentCore Gateway, Identity, Policy; Amazon Bedrock - Return of control và Server-side tool use.

`#AWS` `#AmazonBedrock` `#AgentCore` `#MCP` `#AIAgent` `#EnterpriseAI`
