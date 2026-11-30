---
title: "Các bài blogs đã đăng"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây tổng hợp và giới thiệu ba bài viết kỹ thuật được thực hiện và chia sẻ tới cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj), xuyên suốt từ thiết kế kiến trúc chatbot RAG nội bộ, kiểm soát kết nối công cụ MCP cho AI agent doanh nghiệp đến hạ tầng hóa toàn bộ hệ thống bằng Terraform và GitOps.

### [Blog 1 - Chatbot RAG trên AWS: hỏi tài liệu nội bộ, trả lời kèm nguồn](3.1-blog1/)
Chia sẻ kiến trúc chatbot RAG đưa vào vận hành thực tế trên Amazon Bedrock Knowledge Bases. Bài viết phân tích chi tiết luồng nạp tài liệu tự động (`S3` → `EventBridge` → `Lambda` → `StartIngestionJob` → vector store), luồng hỏi đáp qua `CloudFront` + `AWS WAF` → `API Gateway` → `Lambda` → `RetrieveAndGenerate` → `DynamoDB`, cách duy trì ngữ cảnh bằng `sessionId`, bài toán phân quyền tài liệu sau Cognito và các lưu ý vận hành (IAM, KMS, CloudWatch, CloudTrail data events, AWS Budgets).

### [Blog 2 - Kết nối MCP tool cho AI agent doanh nghiệp trên AWS: chọn cách nào?](3.2-blog2/)
Phân tích cách mở rộng từ chatbot hỏi đáp sang AI agent thực thi tác vụ nghiệp vụ thông qua giao thức Model Context Protocol (MCP) và Amazon Bedrock AgentCore Gateway. Bài viết tách biệt lớp công cụ với lớp agent, so sánh ba phương án kết nối (**Bedrock Agents với `RETURN_CONTROL`**, **Responses API gọi tool phía server**, và **agent tự xây dựng trên AgentCore Runtime**), đồng thời làm rõ xác thực hai chiều, kiểm soát quyền bằng `AgentCore Policy` (Cedar `ENFORCE` / `LOG_ONLY`) và lộ trình triển khai an toàn.

### [Blog 3 - Dựng chatbot RAG trên AWS bằng Terraform: từ sơ đồ đến hạ tầng có thể triển khai lại](3.3-blog3/)
Chuyển đổi toàn bộ kiến trúc chatbot RAG ở Blog 1 sang Infrastructure as Code với sáu module Terraform tách biệt (`storage`, `knowledge-base`, `ingestion`, `chat-api`, `edge`, `observability`). Nội dung trình bày cách tổ chức S3 remote state (`use_lockfile`), quy trình GitHub Actions xác thực qua AWS OIDC và tách quyền `plan` / `apply`, các điểm dễ bỏ sót với hạ tầng RAG (số chiều embedding, gom sự kiện ingestion, WAF ở `us-east-1` cho CloudFront) và kiểm tra drift định kỳ.
