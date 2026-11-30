---
title: "Workshop"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Deploying Student Flea Market on AWS: Serverless & Edge-Secured Architecture

Welcome to the hands-on deployment workshop for **Student Flea Market** — a Cloud-Native secondhand marketplace built for university students (`student-flea-market-be` on ASP.NET Core 8 + `student-flea-market-fe` on Next.js 16).

This workshop guides you through provisioning, securing, automating, testing, and tearing down the AWS infrastructure using **AWS SAM** and **CloudFormation**, while verifying every layer on the **AWS Management Console**.

### Key Architectural Highlights

- **Global Edge Delivery & Origin Protection:** **Amazon CloudFront** serves processed media and acts as the single public entry point for `/api/*` and `/hubs/*`, protected by **AWS WAF** in `us-east-1` and enforced via an `X-Origin-Verify` header.
- **Direct-to-S3 Media Pipeline:** Browsers upload images directly to a private **Amazon S3** bucket (`raw/`) using 10-minute presigned POST policies; **AWS Lambda** (`ImageProcessor` with Magick.NET) converts uploads into `480px` and `1600px` WebP variants under `processed/`, routing failures to an **Amazon SQS** queue.
- **Serverless API & External Pooler:** The entire ASP.NET Core 8 backend runs on demand via **AWS Lambda** behind an **Amazon API Gateway HTTP API**, loading secrets at cold start from **AWS Systems Manager Parameter Store** (`SecureString` + KMS) and querying **Supabase PostgreSQL** over its transaction pooler without NAT Gateways.
- **Optional Realtime Chat Compute:** An optional `realtime` stack deploys the same API container (`linux/arm64`) onto **Amazon ECS Fargate** behind an **Application Load Balancer (ALB)** to serve SignalR `/hubs/chat` during demos, gracefully falling back to REST when disabled to save costs.
- **Zero-Secret CI/CD Automation:** **GitHub Actions** authenticates via **AWS IAM OIDC** (no static access keys) to test, build, and deploy backend stacks automatically, while **Vercel** deploys the static-exported frontend.
- **Full Observability & Cost Control:** Centralized logs, error/p99 alarms, **Amazon SNS** email alerts, **AWS CloudTrail** audit logs, **IAM Access Analyzer**, and **AWS Budgets** keep the entire setup inside the Free Tier / credit budget.

### Workshop Structure

1. [Overview & Architecture](5.1-workshop-overview/)
2. [Prerequisites](5.2-prerequisites/)
3. [Media Pipeline & Storage](5.3-media-pipeline/)
4. [Database, Secrets & Serverless API](5.4-serverless-api/)
5. [Edge Security with AWS WAF](5.5-edge-security/)
6. [Optional Realtime Compute (ECS Fargate)](5.6-realtime-compute/)
7. [CI/CD Automation](5.7-deployment-automation/)
8. [End-to-End Testing & Monitoring](5.8-end-to-end-testing/)
9. [Clean Up Resources](5.9-cleanup/)
