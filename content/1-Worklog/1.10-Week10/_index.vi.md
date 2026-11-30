---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Tuần 10: Xử lý dữ liệu (Glue, Athena) & Ứng dụng Generative AI với Amazon Bedrock

### Mục tiêu tuần 10:

* Hiểu kiến trúc Data Lake phi máy chủ trên Amazon S3 kết hợp AWS Glue và Amazon Athena.
* Nắm nguyên lý thu nhận dữ liệu thời gian thực (Streaming) với Amazon Kinesis Data Streams và Amazon Data Firehose.
* Biết cách tích hợp Generative AI vào backend thông qua Amazon Bedrock và AWS SDK.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học cách phân tầng S3 Data Lake (Raw / Processed / Curated) và lợi ích của định dạng cột Apache Parquet <br> - Tìm hiểu AWS Glue: Data Catalog, Glue Crawler (tự động nhận diện schema) và Glue ETL Job viết bằng PySpark | 16/11/2026 | 16/11/2026 | <https://000035.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/glue/> |
| 3 | - Học Amazon Athena: truy vấn SQL trực tiếp trên S3 không cần server, kỹ thuật phân vùng (Partitioning) và nén dữ liệu để giảm chi phí quét <br> - Tìm hiểu luồng dữ liệu streaming với Kinesis Data Streams & Data Firehose | 17/11/2026 | 17/11/2026 | <https://000106.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/athena/> <br> <https://docs.aws.amazon.com/firehose/> |
| 4 | - Tìm hiểu Generative AI trên AWS với Amazon Bedrock: Foundation Models (Claude, Nova, Titan), Converse API và cách tính phí token <br> - Học kiến trúc RAG với Bedrock Knowledge Bases và kiểm soát an toàn nội dung bằng Bedrock Guardrails | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 5 | - Thực hành gọi Amazon Bedrock Converse API từ backend AWS Lambda (Python `boto3` / Node.js SDK) <br> - Xử lý phản hồi JSON có cấu trúc, cơ chế retry khi gặp throttling và ghi log thống kê lượng token sử dụng | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 6 | - **Thực hành:** Dựng pipeline phân tích mini: đẩy dữ liệu JSON mẫu lên S3, chạy Glue Crawler + Glue ETL chuyển sang Parquet, truy vấn bằng Athena và trả kết quả tổng hợp qua Lambda API | 20/11/2026 | 20/11/2026 | <https://000070.awsfcaj.com/vi/> <br> <https://000106.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 10:

* Hiểu quy trình xây dựng S3 Data Lake chuẩn chỉnh và cách tự động hóa quản lý metadata bằng AWS Glue Data Catalog.
* Nắm được kỹ thuật chuyển đổi dữ liệu thô sang Parquet có partition giúp giảm mạnh dung lượng quét và chi phí truy vấn Athena.
* Tích hợp thành công Amazon Bedrock Converse API vào hàm Lambda backend để xử lý tác vụ AI thông minh mà không cần tự host model.
* Hiểu cách triển khai RAG với Bedrock Knowledge Bases và bảo vệ đầu ra AI bằng Bedrock Guardrails.
