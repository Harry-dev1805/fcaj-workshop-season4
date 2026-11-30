---
title: "Tự động hóa CI/CD (GitHub OIDC & Vercel)"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

Thay vì deploy thủ công từ máy cá nhân hoặc lưu khóa `AWS_ACCESS_KEY_ID` tĩnh trong GitHub Secrets, **Student Flea Market** áp dụng **GitHub Actions + AWS IAM OIDC** cho Backend và tích hợp Git tự động trên **Vercel** cho Frontend static export.

---

### 1. CI/CD Backend: GitHub Actions + OIDC (`github-deploy.yaml`)

1. **Khởi tạo OIDC Identity Provider & IAM Role:**
   - Stack `student-market-dev-github-deploy` tạo IAM Role với Trust Policy giới hạn chặt theo đúng repository (`AWS-Final-Project-Season-4/student-flea-market-be`) và nhánh `main`, cùng bucket lưu artifact triển khai.
   - GitHub Actions xin credential tạm thời qua STS (`AssumeRoleWithWebIdentity`) ở mỗi lần chạy nên hoàn toàn không lưu access key dài hạn trên GitHub.

2. **Luồng Pipeline khi Push/Merge vào `main`:**
   - **Test:** Chạy kiểm thử tự động `dotnet test` trên `StudentFleaMarket.Tests` (`OriginVerifyMiddlewareTests`, `ImageProcessorTests`, `MediaUploadTests`, `AvatarUploadTests`).
   - **Build:** Chạy `sam build` đóng gói Lambda API.
   - **Deploy:** Nhận quyền qua OIDC, chạy `sam deploy` cập nhật stack `student-market-dev` (`SkipDatabaseSeed=true`) và kiểm tra `/health`.
   - **Cơ chế dừng sớm:** Nếu bước test hoặc build lỗi, pipeline dừng ngay trước khi chạm vào tài nguyên trên AWS.

3. **Lưu ý EF Core Migration:**
   - Chạy migration lên Supabase qua Session Pooler *trước khi* merge code thay đổi schema vào `main` để giữ thời gian cold start của Lambda ở mức tối thiểu.

> **Kiểm tra trên Console:** Mở **IAM → Identity providers** xác nhận đã có `token.actions.githubusercontent.com` và kiểm tra tab **Trust relationships** của IAM Role để đảm bảo đã khóa đúng repo/nhánh.

---

### 2. CI/CD Frontend: Next.js Static Export trên Vercel

1. **Kết nối Repo:** Import `student-flea-market-fe` vào **Vercel (gói Hobby — $0)** theo dõi nhánh `main`.
2. **Biến môi trường:** Cấu hình `NEXT_PUBLIC_API_URL=<CloudFrontBaseUrl>/api` (và `NEXT_PUBLIC_GOOGLE_CLIENT_ID` nếu bật Google Sign-In) trong phần Environment Variables của project trên Vercel.
3. **Tự động Build & Deploy:** Mỗi lần đẩy code lên `main`, Vercel tự chạy `next build` (static export) và phát hành qua HTTPS.
4. **Đồng bộ CORS sau khi có Domain Vercel:** Sau khi Vercel cấp domain HTTPS (ví dụ `https://student-flea-market.vercel.app`), deploy lại **cả hai** stack `student-market-dev-media` và `student-market-dev` với tham số `FrontendOrigins=<domain-vercel>` để trình duyệt gọi API và upload presigned S3 hợp lệ.

<!-- Placeholder: chèn ảnh chụp GitHub Actions pass, IAM OIDC Trust Policy và Vercel Dashboard tại static/images/5-Workshop/5.7-Deployment-automation/ -->
