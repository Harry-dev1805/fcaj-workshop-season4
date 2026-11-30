---
title: "Lưu Secret trong SSM Parameter Store"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

Mọi tham số `SecureString` nằm dưới tiền tố `/student-market/dev/api` sẽ được .NET tự động ánh xạ thành key cấu hình tương ứng (dấu `/` chuyển thành dấu `:`):

| Tên tham số trên SSM | Key cấu hình .NET | Giá trị |
| --- | --- | --- |
| `/student-market/dev/api/ConnectionStrings/DefaultConnection` | `ConnectionStrings:DefaultConnection` | Chuỗi kết nối Supabase **transaction** pooler (cổng `6543`, `No Reset On Close=true`) |
| `/student-market/dev/api/Jwt/SecretKey` | `Jwt:SecretKey` | Chuỗi ngẫu nhiên tối thiểu 32 ký tự (khuyến nghị 48+ ký tự) |
| `/student-market/dev/api/OriginVerify/Secret` | `OriginVerify:Secret` | Chuỗi bí mật dùng chung với CloudFront (gắn ở Mục 5.5) |
| `/student-market/dev/api/Email/Password` | `Email:Password` | *(Tùy chọn)* App Password Gmail để gửi email OTP |
| `/student-market/dev/api/Google/ClientId` | `Google:ClientId` | *(Tùy chọn)* Google OAuth Client ID cho đăng nhập Google |

### 1. Khởi tạo các tham số qua AWS CLI

```powershell
function New-Secret { -join ((48..57 + 65..90 + 97..122) | Get-Random -Count 48 | ForEach-Object { [char]$_ }) }
$path = "/student-market/dev/api"

aws ssm put-parameter --name "$path/ConnectionStrings/DefaultConnection" --type SecureString `
  --value "<chuoi-ket-noi-transaction-pooler>" --overwrite --profile student-market --region ap-southeast-1

aws ssm put-parameter --name "$path/Jwt/SecretKey" --type SecureString `
  --value (New-Secret) --overwrite --profile student-market --region ap-southeast-1

$originSecret = New-Secret
aws ssm put-parameter --name "$path/OriginVerify/Secret" --type SecureString `
  --value $originSecret --overwrite --profile student-market --region ap-southeast-1
```

> **Mẹo:** Giữ lại biến `$originSecret` trong phiên PowerShell hiện tại để truyền sang `media-pipeline` ở **Mục 5.5**.

### 2. Kiểm tra lại mà không làm lộ giá trị

#### Kiểm tra bằng CLI
```powershell
aws ssm get-parameters-by-path --path $path --recursive --profile student-market --region ap-southeast-1 `
  --query "Parameters[].{Name:Name,Type:Type}" --output table
```

Đảm bảo tất cả tham số đều có `Type = SecureString` và hạn chế dùng `--with-decryption` nếu không thực sự cần thiết.

#### Đối chiếu trên AWS Management Console
Mở **Systems Manager → Parameter Store**, lọc theo `/student-market/dev/api` và xác nhận cột **Type** hiển thị `SecureString` cùng khóa mã hóa `alias/aws/ssm`.

<!-- Placeholder: chèn ảnh chụp danh sách SSM Parameter Store tại static/images/5-Workshop/5.4-Serverless-api/ -->
