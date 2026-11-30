---
title: "Store secrets in SSM Parameter Store"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

Every `SecureString` stored under `/student-market/dev/api` is automatically mapped by .NET configuration into nested keys (where `/` translates to `:`):

| Parameter Name | .NET Configuration Key | Value Description |
| --- | --- | --- |
| `/student-market/dev/api/ConnectionStrings/DefaultConnection` | `ConnectionStrings:DefaultConnection` | Supabase **transaction** pooler connection string (port `6543`, `No Reset On Close=true`) |
| `/student-market/dev/api/Jwt/SecretKey` | `Jwt:SecretKey` | Random secret string (minimum 32 characters; 48+ recommended) |
| `/student-market/dev/api/OriginVerify/Secret` | `OriginVerify:Secret` | Random secret shared with CloudFront (wired in Step 5.5) |
| `/student-market/dev/api/Email/Password` | `Email:Password` | Optional Gmail App Password for sending OTP verification emails |
| `/student-market/dev/api/Google/ClientId` | `Google:ClientId` | Optional Google OAuth Client ID for Google Sign-In |

### 1. Create Parameters via AWS CLI

```powershell
function New-Secret { -join ((48..57 + 65..90 + 97..122) | Get-Random -Count 48 | ForEach-Object { [char]$_ }) }
$path = "/student-market/dev/api"

aws ssm put-parameter --name "$path/ConnectionStrings/DefaultConnection" --type SecureString `
  --value "<transaction pooler connection string>" --overwrite --profile student-market --region ap-southeast-1

aws ssm put-parameter --name "$path/Jwt/SecretKey" --type SecureString `
  --value (New-Secret) --overwrite --profile student-market --region ap-southeast-1

$originSecret = New-Secret
aws ssm put-parameter --name "$path/OriginVerify/Secret" --type SecureString `
  --value $originSecret --overwrite --profile student-market --region ap-southeast-1
```

> **Tip:** Keep `$originSecret` in your active PowerShell session — you will pass it to the CloudFront configuration in **Step 5.5**.

### 2. Verify Without Exposing Plaintext Values

#### CLI Check
```powershell
aws ssm get-parameters-by-path --path $path --recursive --profile student-market --region ap-southeast-1 `
  --query "Parameters[].{Name:Name,Type:Type}" --output table
```

Confirm every parameter has type `SecureString`. Avoid passing `--with-decryption` unless debugging.

#### AWS Management Console Check
Open **Systems Manager → Parameter Store**, filter by `/student-market/dev/api`, and confirm each parameter displays **Type = SecureString** and **KMS Key ID = alias/aws/ssm**.

<!-- Placeholder: insert screenshot of SSM Parameter Store list from static/images/5-Workshop/5.4-Serverless-api/ -->
