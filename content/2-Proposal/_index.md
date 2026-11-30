---
title: "Proposal"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Student Flea Market
## A Cloud-Native Secondhand Marketplace Platform for University Students

This proposal presents the architecture, end-to-end workflows, cost governance, and implementation plan for **Student Flea Market**, spanning two repositories under the `AWS-Final-Project-Season-4` GitHub organization: **`student-flea-market-be`** (ASP.NET Core 8 Clean Architecture Web API and Lambda image processor) and **`student-flea-market-fe`** (Next.js 16 static-exported frontend). Core AWS services run in **Asia Pacific (Singapore - `ap-southeast-1`)**, with the CloudFront-scoped AWS WAF Web ACL deployed in **US East (N. Virginia - `us-east-1`)**. *(Last updated: 30/11/2026)*

---

### 1. Executive Summary

**Student Flea Market** is a dedicated C2C marketplace built for university students to register and verify student accounts, list and search secondhand items, negotiate with sellers, complete direct purchases or barter exchanges with price-difference compensation, track transaction states, leave ratings, and report abuse. The system enforces four operational roles: **User**, **Moderator**, **Admin**, plus service-account API key access (`ServiceAccount`) for AI moderation workflows.

The architecture adopts a **Cloud-Native Serverless** design to stay comfortably within AWS Free Tier and **$170 in promotional credits** (6-month validity), eliminating 24/7 hourly compute costs when idle while preserving edge security, structured observability, audit trails, and repeatable Infrastructure as Code (AWS SAM / CloudFormation) with GitHub Actions OIDC deployments.

---

### 2. Problem Statement

#### Current Challenges
Students typically buy and sell textbooks, electronics, and dorm items through social media feeds, Facebook/Zalo groups, or personal referrals, which creates clear friction:
- Listings get buried rapidly by newer posts, lacking structured filters by category, price, condition, and campus area, as well as consistent Vietnamese accent-insensitive search.
- Descriptions, condition grades, pricing, and meetup locations are unstandardized, making it difficult for buyers to compare items or check real-time availability.
- Verifying a seller's student status is hard, with no dedicated reputation system or abuse-reporting workflow.
- Price negotiation, bank transfers, and order status tracking are scattered across chat apps without a unified transaction log.
- Peer-to-peer bartering with cash top-up—a common student use case—is unsupported.
- Groups lack structured moderation queues to block spam, prohibited items, and fake accounts.

#### Project Constraints
As a student capstone deployed on an AWS Free Tier account with **$170 credit** valid for 6 months, the architecture prioritizes usage-based managed services and avoids hourly-billed infrastructure running 24/7 (such as NAT Gateways, Amazon RDS, or always-on EC2 instances).

#### Proposed Solution
- **Static Web Frontend (Vercel Hobby - `$0`):** Next.js 16 compiled via static export, supporting Vietnamese and English localization with automatic Git deployments.
- **Serverless API Backend (AWS Lambda + API Gateway HTTP API):** ASP.NET Core 8 on AWS Lambda backed by **Supabase PostgreSQL (Free, Singapore)** over the transaction pooler.
- **Event-Driven Media Pipeline (Amazon S3 + Lambda `ImageProcessor` + CloudFront OAC):** Browsers upload directly to S3 (`raw/`) using presigned POST policies; `ObjectCreated` events trigger Lambda (`Magick.NET`) to generate `480px` and `1600px` WebP derivatives in `processed/`, served globally via CloudFront OAC.
- **Edge Protection (CloudFront + AWS WAF + `X-Origin-Verify`):** CloudFront serves as the sole public entry point to the API and realtime hub, guarded at the edge by AWS WAF rate limits and managed rule groups.
- **Flexible Chat:** REST-based messaging on Lambda by default, plus an optional `realtime` stack (**SignalR on ECS Fargate ARM64 + ALB**) toggled on specifically for live demos and grading.

##### Feature Matrix Across Repositories

| Area | Features | Backend | Frontend |
| --- | --- | --- | --- |
| Account & Auth | Email OTP registration, JWT + refresh token rotation, Google sign-in, password recovery, student profile (university, student ID, dorm, avatar) | `AuthController`, `ProfileController` | `login`, `register`, `forgot-password`, `profile` |
| Seller Verification | Submit seller verification requests for Admin/Moderator approval or rejection | `SellerController`, `AdminSellerController` | `profile`, `admin/users` |
| Listings | Create, edit, remove listings; price, condition, barter flag, meetup spot; up to 8 images/listing; pre-publish moderation | `ItemsController`, `ItemsForSaleController` | Home page, `items/[id]` |
| Search | Accent-insensitive search; filter by category, price range, condition, status; pagination & indexing | `ItemService` | Home page |
| Favorites & Cart | Cross-device favorites sync; automatically purges sold items from carts | `FavoritesController` | `Cart` |
| Transactions | Direct purchase or barter with top-up; COD or VietQR with receipt upload; two-sided confirmation; bidirectional refund lock; auto-complete background worker | `TransactionsController`, `ExchangeRequestsController`, `TransactionAutoCompleteWorker` | `Transactions` |
| Chat | 1-on-1 chat; reply, edit, unsend, pin messages; reactions, emoji, reporting; order-event cards and compact chat widget | `ChatController`, `ChatHub` | `Chat` |
| Trust & Moderation | 1-5 star post-transaction reviews, violation reports, live support chat | `ReviewsController`, `ReportsController`, `SupportController` | `Items`, `Chat` |
| Administration | Listing approval, report resolution, account bans/unbans, category & moderator management, AI service API keys | `Admin*Controller`, `ModeratorController`, `ServiceAccountsController` | `admin`, `admin/listings`, `admin/reports`, `admin/users`, `admin/settings` |

#### Benefits & Return on Investment
- Replaces fragmented social-media trading with a moderated marketplace featuring structured search, escrow-like confirmation flows, and barter support.
- Keeps baseline AWS spend around **$9.50/month** (approx. $0.30/day WAF-only) by avoiding NAT Gateways (approx. $32/mo) and always-on RDS (approx. $20-28/mo), and running the optional realtime stack only for demos (**approx. $1.26/day** vs **approx. $38.40/mo** 24/7).
- Total semester cloud spend remains well inside the **$170 credit** allocation with zero unexpected credit-card charges.

---

### 3. Solution Architecture

![Student Flea Market Solution Architecture](/images/2-Proposal/architecture-clean.png)

#### System Architecture Flow

```text
Browser ──HTTPS──▶ Vercel (Next.js static site)
   │
   ├──HTTPS──▶ CloudFront ◀── AWS WAF (us-east-1)
   │             ├── /api/*  ──(X-Origin-Verify)──▶ API Gateway HTTP API ──▶ Lambda API (.NET 8) ──▶ Supabase PostgreSQL
   │             ├── /hubs/* ──(X-Origin-Verify)──▶ ALB ──▶ ECS Fargate (SignalR, optional) ──┘
   │             └── images  ──(OAC, processed/* only)──▶ S3 media bucket
   └──presigned POST──▶ S3 raw/ ──ObjectCreated──▶ Lambda ImageProcessor ──▶ S3 processed/
                                                        └── on failure ──▶ SQS
Lambda API, Fargate ──▶ SSM Parameter Store (KMS)      CloudWatch alarm ──▶ SNS (email)
```

#### Technology & AWS Services Stack

| Component | Technology / Service | Responsibility |
| --- | --- | --- |
| Web UI | Next.js 16, React 19, TypeScript | Responsive marketplace UI with English & Vietnamese support |
| UI & State | Tailwind CSS 4, shadcn/ui, TanStack Query, Zustand, React Hook Form, Zod | Component design, server/client state sync, and schema validation |
| Frontend Hosting | Vercel (Hobby) | Static asset hosting, managed HTTPS, and Git auto-deploys |
| Edge & CDN | Amazon CloudFront + OAC | Image delivery from private S3 and routing for `/api/*` & `/hubs/*` |
| Web Security | AWS WAF | Per-IP rate limiting (`500 req / 5 min / IP`) plus IP reputation, common, and known-bad-inputs rule sets |
| Public API | Amazon API Gateway HTTP API | Managed HTTPS endpoint, routing, CORS, and throttling (`20 req/s`, burst `50`) |
| Backend Compute | ASP.NET Core 8 on AWS Lambda | JWT authentication, validation, marketplace business logic, ownership checks, and presigned POST signing |
| Relational Database | Supabase PostgreSQL (Free, Singapore), EF Core 8, Npgsql | Users, listings, transactions, messages, reviews, and abuse reports |
| Media Storage & Processing | Amazon S3 + Lambda (`Magick.NET`) | Private bucket (`raw/` & `processed/` WebP `480px` & `1600px`) with versioning and encryption |
| Secrets Management | AWS SSM Parameter Store + AWS KMS | Stores DB connection strings, JWT keys, SMTP password, and `X-Origin-Verify` secret |
| Failures & Monitoring | Amazon SQS, Amazon SNS, Amazon CloudWatch | Image-processing DLQ, structured logs, metrics, and email alarms |
| Audit & Least Privilege | AWS CloudTrail, IAM, IAM Access Analyzer | API audit trail and IAM policy boundary checks |
| Realtime Chat *(Optional)* | Amazon ECS Fargate (ARM64), ALB | Hosts SignalR `ChatHub` during demos |
| Container Build *(Optional)* | AWS CodeBuild, Amazon ECR | Builds Linux ARM64 API images on AWS |
| CI/CD & IaC | GitHub Actions + OIDC, AWS SAM & CloudFormation | Automated testing, builds, and repeatable stack provisioning |

#### CloudFormation / SAM Stacks

| Stack | Template | Region | Key Resources |
| --- | --- | --- | --- |
| `student-market-dev-media` | `media-pipeline.yaml` | `ap-southeast-1` | S3, Lambda ImageProcessor, SQS, CloudFront + OAC, Alarms, SNS |
| `student-market-dev` | `api.yaml` | `ap-southeast-1` | Lambda API (`1,024 MB`, `30s`), HTTP API, Log Group, Alarm |
| `student-market-dev-edge` | `edge-waf.yaml` | `us-east-1` | AWS WAF Web ACL (`scope CLOUDFRONT`) |
| `student-market-dev-realtime` *(optional)* | `realtime.yaml` | `ap-southeast-1` | ALB, ECS Fargate `0.25 vCPU / 0.5 GB` |
| `student-market-dev-build` *(optional)* | `build.yaml` | `ap-southeast-1` | ECR, ARM CodeBuild project |
| `student-market-dev-github-deploy` | `github-deploy.yaml` | `ap-southeast-1` | GitHub OIDC IAM Role, deployment artifact bucket |

#### Security Design
- Dedicated least-privilege IAM role per Lambda function; GitHub Actions uses **OIDC** temporary tokens with zero long-lived AWS access keys stored in GitHub.
- JWT-protected user endpoints extract the caller's user ID strictly from verified token claims to enforce resource ownership and moderation privileges.
- Direct API Gateway requests lacking the secret `X-Origin-Verify` header injected by CloudFront are rejected, preventing WAF bypass.
- Private S3 media bucket enforces encryption, Block Public Access, and disabled ACLs; CloudFront OAC grants read access exclusively to `processed/*`.
- Presigned S3 POST policies expire in `10 minutes` and restrict exact object keys, MIME types (`JPEG`/`PNG`/`WebP`), and max size (`10 MB`; `5 MB` for avatars).
- Secrets live in SSM Parameter Store as `SecureString`, and CORS restricts requests solely to the authorized frontend origin.

---

### 4. Technical Implementation

#### End-to-End User Flow
1. Students sign up, verify via email OTP, and log in using email/password or Google sign-in.
2. Users wishing to sell submit a seller verification request reviewed by Admin/Moderator.
3. Sellers publish listings (up to 8 photos), held in pending review until Moderator approval.
4. Buyers browse with accent-insensitive search and filters, save favorites/cart items, and message sellers to negotiate.
5. Buyers place direct orders or barter proposals with optional cash top-up; sellers accept or reject exchange requests.
6. Parties settle via COD or VietQR (with receipt image) and confirm handover; a background worker auto-completes eligible orders.
7. Both parties rate each other (1–5 stars) and can report policy violations to Moderators/Admins.

#### API & Media Processing Flows
- **API Flow:** Next.js static site on Vercel → CloudFront + AWS WAF → `X-Origin-Verify` forwarded to API Gateway HTTP API → on-demand ASP.NET Core 8 Lambda → cold start loads secrets from SSM Parameter Store → validates JWT and queries Supabase PostgreSQL via transaction pooler → emits logs/metrics to CloudWatch and alerts via SNS. When `realtime` is active, WebSockets connect via `/hubs/chat` through CloudFront and ALB to ECS Fargate, falling back transparently to REST when disabled.
- **Image Pipeline:** Authenticated seller requests upload policy → API returns `10-minute` presigned S3 POST policy → browser uploads straight to S3 `raw/` (bypassing Lambda API) → S3 `ObjectCreated` invokes `ImageProcessor` Lambda to emit `thumbnail.webp` (`480px`) and `large.webp` (`1600px`) into `processed/` (errors routed to SQS) → frontend confirms listing metadata → CloudFront caches & serves WebP images via OAC.

#### Development & Deployment Workflow

| Stage | Backend (`student-flea-market-be`) | Frontend (`student-flea-market-fe`) |
| --- | --- | --- |
| Local Dev | `dotnet run` with PostgreSQL & LocalStack (S3 + Lambda emulation) | `npm run dev` pointed at local API |
| Source Control | Feature branches merged to `main` | Feature branches merged to `main` |
| Test & Build | GitHub Actions runs `dotnet test` + `sam build` | Vercel runs `next build` (static export) |
| Deploy | OIDC role runs `sam deploy` for the API stack + health check | Vercel auto-deploys to production domain |
| Manual Steps | Apply EF Core migrations on Supabase before merge (`SkipDatabaseSeed=true`); update SSM params; deploy `media`, `edge`, `realtime` stacks via scripts | Redeploy upon `NEXT_PUBLIC_API_URL` updates |

---

### 5. Timeline & Milestones

Aligned with the 12-week **First Cloud AI Journey (14/09/2026 – 14/12/2026)** internship:

- **Month 1 (Weeks 1–4 | 14/09 – 09/10/2026):** Core AWS foundations (IAM, VPC, EC2, ELB/ASG, Route 53, CloudFront, S3), requirements analysis for Student Flea Market, cost-aware serverless architecture design, and initial console prototyping.
- **Month 2 (Weeks 5–8 | 12/10 – 06/11/2026):** Supabase PostgreSQL schema design, ASP.NET Core 8 Clean Architecture API + Next.js 16 frontend development, SAM/CloudFormation IaC stacks (`media`, `api`, `edge` WAF live from Nov 17), and GitHub Actions OIDC CI/CD.
- **Month 3 (Weeks 9–12 | 09/11 – 14/12/2026):** CloudWatch/SNS/CloudTrail observability, optional `realtime` SignalR Fargate stack (tested from Nov 23), end-to-end integration testing, AWS Cost Explorer audit, technical documentation, and final capstone demonstration.

---

### 6. Budget Estimation & Cost Controls

All prices are USD on-demand rates in **Asia Pacific (Singapore)** (CloudFront WAF uses global pricing) and cross-checked against actual **AWS Cost Explorer** usage in November 2026.

#### Demo-Scale Usage Assumptions (Monthly)
- Active users: approx. 200 students · API requests: approx. 10,000–50,000 · Uploaded images: approx. 2,000 images (raw + 2 WebP outputs, approx. 1 GB) · CloudFront egress: `< 10 GB` · CloudWatch logs (14-day retention): `< 1 GB`.

#### Baseline Monthly AWS Costs

| Service | Configuration | Unit Pricing | Est. / Month |
| --- | --- | --- | ---: |
| AWS WAF | 1 Web ACL + 4 rules | $5/Web ACL + $1/rule + $0.60/1M req | **\~$9.00** |
| AWS Lambda | API & ImageProcessor (1,024 MB) | Free 1M requests & 400,000 GB-s/month | \~$0.00 |
| Amazon API Gateway | HTTP API | \~$1.33/1M requests | \~$0.01–0.07 |
| Amazon S3 | Media bucket, 30-day version retention | $0.025/GB-month; $0.005/1,000 PUTs | \~$0.05–0.10 |
| Amazon CloudFront | Media CDN & API routing (`PriceClass_200`) | Free 1 TB & 10M requests/month | $0.00 |
| SQS, SNS, CloudWatch | DLQ, email alerts, 14-day logs, alarms | Within Free Tier | $0.00 |
| SSM Parameter Store, KMS | Standard `SecureString`, AWS managed key | Free | $0.00 |
| ECR, CodeBuild | API image store, ARM build minutes | $0.10/GB-month; per-minute build billing | < $0.10 |
| IAM, CloudFormation, Budgets | Roles, SAM stacks, 1 budget | Free | $0.00 |
| **Baseline Total** | | | **\~$9.50/month** |

#### Optional Realtime Stack & Off-AWS Services

| Component | Configuration / Plan | Per Day | Per Month (24/7) | Notes |
| --- | --- | ---: | ---: | --- |
| Application Load Balancer | 1 ALB, minimal LCU | \~$0.60 | \~$18.40 | Teardown after demos |
| AWS Fargate | 1 ARM64 task (0.25 vCPU / 0.5 GB) | \~$0.30 | \~$9.00 | Setting `DesiredCount=0` alone still incurs ALB + IPv4 charges |
| Public IPv4 Addresses | 2 ALB + 1 task ($0.005/hr/IP) | \~$0.36 | \~$10.95 | Delete full `realtime` stack when idle |
| **Realtime Stack Total** | | **\~$1.26** | **\~$38.40** | Approx. $6.30/month for 5 demo days/month |
| Vercel (`Hobby`) | Next.js static hosting | — | **$0** | Non-commercial usage |
| Supabase (`Free`) | PostgreSQL Singapore (500 MB) | — | **$0** | Auto-pauses after 7 days idle; backed up via `pg_dump` |
| GitHub Actions (`Free`) | Backend CI/CD | — | **$0** | 2,000 free min/month on private repos |

#### Actual Recorded Usage (AWS Credit)
- **October 2026:** approx. **$0.07** (early EC2/RDS console exploration — covered by credit).
- **November 01–28, 2026:** approx. **$11.69** (Realtime stack from Nov 23: ELB $3.35, Public IPv4 $2.14, Fargate $1.64; AWS WAF from Nov 17: $3.45; one-time RDS/EC2 credit activation activity: $0.95 — covered by credit). Observed daily spend matches estimates (approx. $0.30/day WAF-only, $1.56/day with realtime enabled) with zero out-of-pocket card charges.

#### Six-Pillar Cost Control Strategy
1. **Monitoring & Alerts:** AWS Budgets (`AWS-FreeTier-Budget` at $10/mo, plus planned 50%/80% alerts on the $170 credit), free Cost Anomaly Detection (`Default-Services-Monitor`), Cost Explorer (`RECORD_TYPE = Usage`), cost allocation tags (`Project=StudentMarket`, `Environment=dev`), and CloudWatch → SNS alarms.
2. **Cost-Aware Architecture:** Zero hourly infrastructure in the default stack (no NAT Gateway at approx. $32/mo, RDS, or EC2); HTTP API (around 70% cheaper than REST API); SSM `SecureString` instead of Secrets Manager ($0.40/secret/mo); Vercel + Supabase instead of Amplify/RDS.
3. **Traffic & Abuse Caps:** WAF rate limiting (500 req / 5 min / IP), API Gateway throttling (20 req/s, burst 50), `X-Origin-Verify` WAF-bypass guard, 10 MB presigned POST caps (8 images/listing), and SignalR message limits (64 KB, 1,000 chars).
4. **Data & Log Lifecycle:** Auto-delete `raw/` after 7 days, noncurrent S3 versions after 30 days, incomplete multipart uploads after 7 days, CloudWatch logs 14 days, ECR lifecycle `KeepImages=5`, and paid S3 audit/detailed metrics disabled in `dev`.
5. **On-Demand Realtime Stack:** Deploy only for demos (`.\Production\deploy.ps1 -Only realtime`, approx. 8–10 min) and tear down immediately afterward (`.\Production\teardown.ps1 -Only realtime`); chat gracefully falls back to REST. Eligible accounts can also switch to CloudFront flat-rate Free (`SubscribeFreePlan`) to save approx. $9/mo on WAF.
6. **Team Engineering Discipline:** Daily local dev via LocalStack + Docker; single `dev` AWS environment; CI/CD deploy only on pushes to `main`; manual EF Core migrations (`SkipDatabaseSeed=true`); weekly Cost Explorer reviews and full `sam delete` cleanup at handoff.

---

### 7. Risk Assessment

| Risk | Impact / Likelihood | Mitigation & Contingency |
| --- | --- | --- |
| Leaving optional `realtime` stack (ALB + Fargate + Public IPv4) running 24/7 or scaling `DesiredCount=0` without stack teardown (approx. $0.96–$1.26/day) | High / Medium | Run `teardown.ps1 -Only realtime` immediately post-demo; enforce $10/mo AWS Budget and Cost Anomaly Detection alerts |
| API spam or oversized uploads driving up Lambda execution and S3 storage costs | Medium / Medium | Enforce WAF rate limits + API Gateway throttling (`429`), block direct API Gateway calls via `X-Origin-Verify`, and reject `>10 MB` files via presigned POST & `ImageProcessor` |
| Supabase Free tier constraints (500 MB cap, 7-day inactivity pause, no automated PITR backup) | Medium / Low | Take regular `pg_dump` backups; connect via transaction pooler; swap connection string cleanly to Amazon RDS (`db.t4g.micro`) if full-AWS hosting is required |
| Configuration drift or credential exposure | High / Low | Manage all stacks via SAM/CloudFormation, authenticate CI with GitHub OIDC, store secrets in SSM `SecureString`, and audit via CloudTrail |

---

### 8. Expected Outcomes & Future Extensions

#### Key Deliverables
- A production-structured, Cloud-Native **Student Flea Market** platform with multi-layer edge security, event-driven WebP image processing, automated OIDC CI/CD, and modular SAM/CloudFormation templates.
- Full semester AWS footprint governed within the **$170 AWS Credit** allowance with verified Cost Explorer telemetry.

#### Optional Extensions (Not Enabled by Default)

| Extension | Description | Est. Additional Cost |
| --- | --- | --- |
| AI Image Moderation | Use Amazon Rekognition to screen uploaded images before listing approval via existing service account | \~$1 / 1,000 images |
| Category & Tag Suggestions | Use lightweight Amazon Bedrock models to suggest categories from listing titles/descriptions | Few cents / 1,000 listings |
| Frontend on AWS Amplify | Fallback option if full-AWS hosting is mandated | \~$0–2/month |
| Migrate DB to Amazon RDS | Switch from Supabase to `db.t4g.micro` Single-AZ (`20 GB gp3`) | +$20–28/mo (24/7), \~$8–12/mo scheduled |
| Lambda Cost Optimization | Move to `arm64` Graviton (approx. 20% savings), ReadyToRun, Power Tuning, 7-day logs, reserved concurrency | Net cost reduction |
| Operational Upgrades | Automate EF migrations in CI/CD, upgrade runtime to `.NET 10`, integrate online payment gateway | $0 (gateway fees only) |
