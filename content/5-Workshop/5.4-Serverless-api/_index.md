---
title: "Database, Secrets & Serverless API"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

In **Student Flea Market**, the entire ASP.NET Core 8 Web API runs inside a single on-demand **AWS Lambda** function (`AddAWSLambdaHosting(LambdaEventSource.HttpApi)` in `Program.cs`) fronted by an **Amazon API Gateway HTTP API** and backed by **Supabase PostgreSQL**.

### Architectural Rationale

- **API Gateway HTTP API vs REST API:** HTTP API provides REST/JSON routing, CORS, and throttling (20 requests/s, burst 50) at roughly 70% lower cost than REST API without requiring API keys or usage plans.
- **No VPC / No NAT Gateway:** Running Lambda outside a VPC eliminates NAT Gateway hourly/data charges (approx. $32/month) while connecting cleanly to Supabase PostgreSQL over the IPv4 **transaction pooler (`port 6543`)**.
- **SSM Parameter Store (`SecureString`):** At cold start, `Program.cs` loads `/student-market/dev/api` via `builder.Configuration.AddSystemsManager(ssmConfigPath)` (non-optional — missing parameters fail fast). Secrets never appear in CloudFormation templates or Lambda environment variables, and encryption uses the free AWS-managed key `aws/ssm`.

### Steps in This Module

1. [Store secrets in SSM Parameter Store](5.4.1-store-secrets/)
2. [Deploy the API stack](5.4.2-deploy-api/)
3. [Test the API](5.4.3-test-api/)
