---
title: "Kiểm thử Pipeline xử lý ảnh"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

Trên môi trường thật, trình duyệt upload bằng presigned POST policy do Backend cấp. Trước khi deploy API, ta giả lập luồng này bằng AWS CLI với đúng định dạng object key của hệ thống: `raw/users/{userId}/items/{itemId}/{uploadId}.{ext}`.

### 1. Upload ảnh thử nghiệm lên `raw/`

```powershell
$bucket   = "<MediaBucketName>"
$cdn      = "<CloudFrontBaseUrl>"
$userId   = [guid]::NewGuid(); $itemId = [guid]::NewGuid(); $uploadId = [guid]::NewGuid()

aws s3 cp .\test.jpg "s3://$bucket/raw/users/$userId/items/$itemId/$uploadId.jpg" `
  --content-type image/jpeg --profile student-market --region ap-southeast-1
```

### 2. Kiểm tra file WebP đầu ra & Giới hạn truy cập OAC

Đợi vài giây để `ImageProcessor` (`LARGE_MAX_WIDTH=1600`, `THUMBNAIL_MAX_WIDTH=480`, `WEBP_QUALITY=82`) xử lý xong, rồi kiểm tra thư mục `processed/`:

```powershell
aws s3 ls "s3://$bucket/processed/items/$itemId/$uploadId/" --profile student-market --region ap-southeast-1
```

Kết quả kỳ vọng gồm 2 file `large.webp` và `thumbnail.webp`. Sau đó kiểm tra quyền truy cập qua CloudFront:

```powershell
# Kỳ vọng 200 - ảnh đã xử lý đi qua CloudFront OAC
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/processed/items/$itemId/$uploadId/thumbnail.webp"

# Kỳ vọng 403 - thư mục raw/ không bao giờ truy cập được qua CloudFront
curl.exe -s -o NUL -w "%{http_code}`n" "$cdn/raw/users/$userId/items/$itemId/$uploadId.jpg"
```

### 3. Xem CloudWatch Logs & Kiểm thử SQS Dead-Letter Queue

Xem log thực thi của `ImageProcessor`:

```powershell
$fn = (aws cloudformation describe-stacks --stack-name student-market-dev-media --profile student-market --region ap-southeast-1 `
  --query "Stacks[0].Outputs[?OutputKey=='ImageProcessorFunctionName'].OutputValue" --output text)
aws logs tail "/aws/lambda/$fn" --since 10m --profile student-market --region ap-southeast-1
```

Để kiểm chứng luồng xử lý lỗi, hãy đổi tên một file văn bản `.txt` thành `.jpg` và upload vào `raw/`:
1. `ImageProcessor` kiểm tra định dạng thực tế (`MAX_SOURCE_BYTES = 10 MB`, kiểm tra nội dung qua Magick.NET) và từ chối file giả mạo.
2. Sau 2 lần retry bất đồng bộ của Lambda, mở **AWS Management Console → Amazon SQS → Queues** để xác nhận event lỗi đã rơi vào hàng đợi DLQ và kích hoạt email cảnh báo qua SNS.

<!-- Placeholder: chèn ảnh chụp S3 processed WebP, SQS DLQ và CloudWatch log tại static/images/5-Workshop/5.3-Media-pipeline/ -->
