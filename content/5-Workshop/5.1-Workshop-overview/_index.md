---
title: "Overview & Architecture"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. System Architecture Diagram

**Student Flea Market** separates core always-needed serverless workloads (`media`, `api`, `edge`) from optional demo workloads (`realtime`, `build`), keeping idle costs near zero while preserving enterprise-grade security and observability.

![Student Flea Market Solution Architecture](/images/2-Proposal/architecture-clean.png)

<!-- Placeholder: add additional high-resolution workshop overview diagram if uploaded to static/images/5-Workshop/ -->

#### Core Data & Request Flows

1. **Direct Media Upload & WebP Processing Flow:**
   - An authenticated seller requests an upload slot via `POST /api/Items/sell/{id}/images/presign`.
   - Lambda API verifies seller ownership, MIME type (`JPEG`/`PNG`/`WebP`), max file count (8 images/listing), and max file size (10 MB), returning a 10-minute **presigned S3 POST policy** scoped strictly to `raw/users/{userId}/items/{itemId}/{uploadId}.{ext}`.
   - The browser uploads straight to the private S3 bucket (`raw/`), never streaming binary image payloads through API Gateway or Lambda API.
   - `s3:ObjectCreated` triggers **`ImageProcessor` Lambda**, generating `large.webp` (1600px max width) and `thumbnail.webp` (480px max width, quality 82) under `processed/`, while original `raw/` files expire automatically after `7 days`. Failed invocations retry twice before landing in the encrypted **SQS DLQ**.
2. **Protected API Request Flow:**
   - Users open the Next.js static site hosted on **Vercel** and call the API via **CloudFront**.
   - **AWS WAF** (`us-east-1`) evaluates rate limits (500 req / 5 min / IP) and managed rule sets before forwarding `/api/*` to **API Gateway HTTP API** with the secret `X-Origin-Verify` header.
   - `OriginVerifyMiddleware` rejects direct calls to the API Gateway URL lacking a valid header (`403 ORIGIN_NOT_ALLOWED`), while `Lambda API` validates JWTs and queries **Supabase PostgreSQL** via transaction pooler (`port 6543`).
3. **Optional Realtime Chat Flow:**
   - When `realtime.yaml` is deployed for demos, WebSockets on `/hubs/chat?access_token=<jwt>` route through CloudFront and an **ALB** to an **ARM64 ECS Fargate** task running SignalR `ChatHub`. When torn down, chat transparently falls back to REST endpoints on Lambda.

---

### 2. CloudFormation / SAM Stacks Overview

| Stack | Template | Region | Purpose & Main Resources | Workshop Scope |
| --- | --- | --- | --- | --- |
| `student-market-dev-media` | `media-pipeline.yaml` | `ap-southeast-1` | Private S3 bucket, `ImageProcessor` Lambda, SQS DLQ, CloudFront + OAC, SNS, CloudWatch alarms, CloudTrail, IAM Access Analyzer | Core (Step 5.3) |
| `student-market-dev` | `api.yaml` | `ap-southeast-1` | API Lambda (1,024 MB, 30s), API Gateway HTTP API, Log Group, Alarms | Core (Step 5.4) |
| `student-market-dev-edge` | `edge-waf.yaml` | **`us-east-1`** | AWS WAF Web ACL (`CLOUDFRONT` scope, 4 rules) | Core (Step 5.5) |
| `student-market-dev-realtime` | `realtime.yaml` | `ap-southeast-1` | ALB + ECS Fargate ARM64 (0.25 vCPU / 0.5 GB) for SignalR | Optional Demo (Step 5.6) |
| `student-market-dev-build` | `build.yaml` | `ap-southeast-1` | Amazon ECR + ARM64 AWS CodeBuild project | Optional Demo (Step 5.6) |
| `student-market-dev-github-deploy` | `github-deploy.yaml` | `ap-southeast-1` | GitHub Actions OIDC IAM Role + SAM artifact bucket | Automation (Step 5.7) |

---

### 3. Tech Stack Summary

| Layer | Technology / Service |
| --- | --- |
| **Frontend** | Next.js 16 (Static Export), React 19, TypeScript, Tailwind CSS 4, shadcn/ui, TanStack Query, Zustand, React Hook Form + Zod — hosted on **Vercel Hobby** |
| **Backend** | ASP.NET Core 8 (Clean Architecture: API, Application, Domain, Infrastructure), EF Core 8, Npgsql, FluentValidation, Mapster, Serilog, SignalR |
| **Image Worker** | .NET 8 AWS Lambda (`StudentFleaMarket.ImageProcessor`) using Magick.NET |
| **Database** | PostgreSQL on **Supabase (Singapore)** — Session Pooler for EF migrations, Transaction Pooler (`port 6543`) for Lambda |
| **AWS Core & Security** | S3, CloudFront (OAC, `PriceClass_200`), AWS WAF, API Gateway HTTP API, SSM Parameter Store (`SecureString` + KMS `aws/ssm`), IAM, IAM Access Analyzer, CloudTrail |
| **Monitoring & Costs** | CloudWatch Logs/Alarms, SQS DLQ, SNS Email Alerts, AWS Budgets, Cost Explorer |
| **IaC & CI/CD** | AWS SAM, CloudFormation, GitHub Actions + OIDC, Docker multi-stage `linux/arm64` build |

---

### 4. Estimated Time & Cost Governance

- **Estimated Completion Time:** About 2.5 – 3.5 hours (including optional Realtime & CI/CD sections).
- **Baseline AWS Workshop Cost:** Lambda, API Gateway HTTP API, S3, CloudFront, SQS, SNS, SSM Standard, and CloudWatch remain within AWS Free Tier allowances for workshop traffic. The primary fixed cost is **AWS WAF** (approx. $5/Web ACL + $1/rule = **$9.00/month**, prorated hourly).
- **Optional Realtime Stack Cost:** **ALB + ARM64 Fargate + 3 Public IPv4 addresses** cost approx. **$1.26/day** ($38.40/month if left on 24/7). Deploy this stack only during demos and tear it down immediately in **Step 5.9**.
