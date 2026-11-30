---
title: "Blog 1 - Chatbot RAG trên AWS"
date: 2026-11-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Chatbot RAG trên AWS: hỏi tài liệu nội bộ, trả lời kèm nguồn

> “Quy trình thanh toán công tác phí nằm ở đâu?”  
> “Nhân viên thử việc có được nghỉ phép không?”  
> “Bản hướng dẫn này còn hiệu lực không?”

Thông tin thường đã có trong công ty. Nhưng để trả lời một câu hỏi, nhân viên vẫn phải tìm trong nhiều tệp PDF, mở wiki, kiểm tra phiên bản rồi hỏi thêm người phụ trách.

Đó là một bài toán phù hợp để bắt đầu với chatbot RAG trên Amazon Bedrock. Mình chia sẻ kiến trúc trong hình, từ lúc nạp tài liệu đến khi người dùng nhận được câu trả lời, cùng những điểm cần chú ý khi đưa vào sử dụng nội bộ.

### Sơ đồ kiến trúc

![Sơ đồ kiến trúc Chatbot RAG trên AWS](/images/3-BlogsPosted/ai-rag-aws-v2.png)

<!-- Placeholder: bổ sung ảnh chụp bài đăng khi người dùng upload -->

### 1. RAG hoạt động như thế nào?

RAG là viết tắt của Retrieval-Augmented Generation, kết hợp tìm kiếm thông tin với tạo câu trả lời.

Khi có câu hỏi, hệ thống tìm những đoạn tài liệu liên quan rồi đưa chúng cho mô hình làm ngữ cảnh. Mô hình dựa vào đó để tổng hợp nội dung; ứng dụng hiển thị thêm nguồn để người dùng kiểm tra.

Ví dụ, với câu hỏi về công tác phí, chatbot sẽ tìm trong chính sách công tác phí của công ty. Khi chính sách thay đổi, bạn cập nhật tài liệu và đồng bộ lại kho tri thức, không cần huấn luyện lại mô hình cho mỗi lần sửa quy định.

Tuy nhiên, RAG vẫn có thể trả lời sai nếu tìm nhầm tài liệu, dùng bản cũ hoặc diễn giải thiếu căn cứ. Phần trích nguồn giúp người dùng kiểm tra lại câu trả lời.

### 2. Luồng nạp tài liệu: các bước A1–A5 trong hình

Quản trị viên đưa tài liệu đã duyệt lên Amazon S3. Nội dung từ wiki cần được xuất hoặc đồng bộ sang định dạng phù hợp nếu đi theo luồng này.

Khi đã bật và cấu hình tích hợp sự kiện, S3 gửi sự kiện sang EventBridge. EventBridge kích hoạt Lambda để gọi `StartIngestionJob`, bắt đầu đồng bộ dữ liệu vào Bedrock Knowledge Base.

Theo cấu hình đã chọn, hệ thống phân tích tài liệu, chia nội dung thành các đoạn nhỏ và tạo embedding. Có thể hiểu embedding là cách biểu diễn nội dung bằng các giá trị số để phục vụ tìm kiếm theo ngữ nghĩa.

Các vector được lưu vào vector store, chẳng hạn S3 Vectors hoặc OpenSearch Serverless như trong sơ đồ.

Hai điểm cần lưu ý:

* Tải tệp lên S3 chưa có nghĩa là chatbot đã dùng được tài liệu đó. Cần kiểm tra kết quả đồng bộ.
* `StartIngestionJob` đồng bộ cả data source. Khi cập nhật nhiều tệp, nên gom sự kiện và xử lý trường hợp đã có job đang chạy.

Ngay từ bước chuẩn bị dữ liệu, nên gắn metadata như phòng ban, ngày hiệu lực và phạm vi truy cập. Những thông tin này sẽ giúp chọn đúng tài liệu ở bước hỏi đáp.

### 3. Luồng hỏi đáp: các bước 1–8 trong hình

Nhân viên đăng nhập và gửi câu hỏi qua giao diện web. CloudFront phân phối giao diện; AWS WAF áp dụng các rule bảo vệ đã cấu hình.

API Gateway xác thực yêu cầu, sau đó chuyển đến Lambda. Backend xác định người dùng, kiểm tra quyền sở hữu phiên và phạm vi tài liệu được phép đọc.

Lambda gọi `RetrieveAndGenerate`. Bedrock tìm những đoạn liên quan trong phạm vi cho phép, cung cấp ngữ cảnh cho mô hình và trả về câu trả lời cùng thông tin trích dẫn.

Ứng dụng lưu hội thoại vào DynamoDB, hiển thị kết quả và nguồn tài liệu để nhân viên kiểm tra.

Với câu hỏi tiếp nối như “Vậy trường hợp thử việc thì sao?”, ứng dụng cần duy trì đúng phiên hội thoại. `RetrieveAndGenerate` tạo `sessionId` ở lần gọi đầu; backend lưu và dùng lại giá trị này cho các lượt tiếp theo trong cùng phiên.

Chỉ lưu lịch sử trong DynamoDB chưa đủ để mô hình tự biết nội dung các lượt trước.

### 4. Đăng nhập rồi, có được đọc mọi tài liệu không?

Đây là phần cần thiết kế rõ trước khi mở cho nhiều người dùng.

Cognito giúp xác định người dùng là ai. Backend vẫn phải quyết định người đó được đọc tài liệu nào.

Ví dụ, mọi nhân viên có thể xem quy định nghỉ phép chung, nhưng tài liệu lương chỉ dành cho một nhóm có quyền. Bộ lọc truy xuất cần được xây dựng từ danh tính đã xác minh, không để người dùng tự chọn quyền bằng tham số gửi từ trình duyệt.

Cũng cần kiểm tra cả đoạn trích và đường dẫn nguồn. Nếu câu trả lời đã được lọc nhưng phần nguồn vẫn lộ nội dung hạn chế, việc phân quyền chưa hoàn chỉnh.

Bedrock Guardrails hỗ trợ kiểm soát đầu vào và câu trả lời theo cấu hình. Tuy nhiên, Guardrails không thay thế phân quyền và không lọc các tham chiếu tài liệu thô được trả về trong luồng này.

### 5. Khi đưa vào dùng thật, cần theo dõi gì?

Ngoài chất lượng câu trả lời, mình sẽ chú ý các phần sau:

* **IAM:** mỗi thành phần chỉ có quyền cần thiết cho công việc của nó.
* **Mã hóa và log:** bảo vệ dữ liệu, xác định nội dung được ghi và thời hạn lưu.
* **CloudWatch:** theo dõi lỗi, độ trễ, trạng thái đồng bộ và các chỉ số ứng dụng.
* **CloudTrail:** cấu hình data events cho Knowledge Bases nếu cần kiểm toán các lần `Retrieve` và `RetrieveAndGenerate`; các sự kiện này không được ghi mặc định.
* **Chi phí:** đo cả quá trình nạp dữ liệu, lưu trữ, truy xuất và sinh câu trả lời; dùng AWS Budgets để hỗ trợ cảnh báo.

Trước khi mở rộng, hãy thử các câu hỏi có đáp án rõ ràng, câu hỏi cần tổng hợp nhiều nguồn, câu hỏi không đủ dữ liệu và câu hỏi về tài liệu người dùng không được phép đọc.

Nếu bắt đầu làm, mình sẽ chọn một nhóm tài liệu nhỏ đã được duyệt, chuẩn bị bộ câu hỏi nghiệp vụ, kiểm tra câu trả lời và nguồn trích dẫn rồi mới mở rộng sang các phòng ban khác.

Khi chatbot đã trả lời được từ tài liệu, bước tiếp theo có thể là cho agent tạo đơn nghỉ phép, mở ticket hoặc tra cứu đơn hàng. Phần kết nối công cụ qua MCP mình sẽ chia sẻ ở bài tiếp theo.

Nếu triển khai trong công ty, bạn muốn bắt đầu với tài liệu nhân sự, quy trình vận hành hay hướng dẫn sản phẩm?

---

**Tài liệu tham khảo:**  
AWS Docs — Amazon Bedrock Knowledge Bases, `RetrieveAndGenerate`; AWS Security Reference Architecture — Data and retrieval.

`#AWS` `#AmazonBedrock` `#RAG` `#GenerativeAI` `#EnterpriseAI`
