---
title: "Prerequisites"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Required Local Tools

Install the following tools on your workstation (all CLI examples in this workshop use **Windows PowerShell**):

| Tool | Purpose | Verification Command |
| --- | --- | --- |
| **AWS CLI v2** | Interact with AWS services & CloudFormation | `aws --version` |
| **AWS SAM CLI** | Validate, build, and deploy SAM/CloudFormation templates | `sam --version` |
| **.NET 8 SDK** | Compile API & ImageProcessor Lambda functions, run EF Core migrations | `dotnet --version` |
| **Docker** *(optional)* | Required only if running LocalStack tests or building the ECS Fargate image (Step 5.6) | `docker --version` |
| **Git** | Clone `student-flea-market-be` and `student-flea-market-fe` | `git --version` |
| **curl** | Test HTTP status codes against CloudFront, WAF, and API Gateway | `curl.exe --version` |

---

### 2. AWS Account, IAM User & Billing Guardrail

1. **Create a Dedicated IAM User (Avoid Root):**
   - Sign in to **AWS Management Console → IAM → Users → Create user** (e.g., `student-market`).
   - Grant permissions covering CloudFormation, S3, Lambda, API Gateway, IAM roles, SQS, SNS, CloudWatch, CloudFront, WAF, SSM, KMS (via SSM), CloudTrail, IAM Access Analyzer (plus ECS/EC2/ECR/CodeBuild if testing the optional Step 5.6).
   - Generate an **Access key** under **Security credentials** for local CLI usage.

2. **Configure Named AWS Profile (`ap-southeast-1`):**

```powershell
aws configure --profile student-market
# Default region name: ap-southeast-1
# Default output format: json

aws sts get-caller-identity --profile student-market
```

3. **Set Up an AWS Budget Before Deploying:**
   - Open **AWS Management Console → Billing and Cost Management → Budgets → Create budget**.
   - Choose **Customize (advanced) → Cost budget**, set monthly limit to **$10.00**, name it `AWS-FreeTier-Budget`, and add your email recipient for actual/forecasted threshold alerts (e.g., 50% and 80%).

<!-- Placeholder: insert screenshot of IAM User & AWS Budget alert setup from static/images/5-Workshop/5.2-Prerequisites/ -->

---

### 3. Supabase PostgreSQL Database & Migrations

1. Create a free **Supabase** project in the **Singapore (`ap-southeast-1`)** region.
2. Collect **two** connection strings from **Project Settings → Database → Connection string**:
   - **Session Pooler** (for running EF Core migrations from your local machine).
   - **Transaction Pooler (port 6543)** with `No Reset On Close=true` (for the Lambda API in Step 5.4 — Lambda runs outside a VPC and Supabase direct DB hosts are IPv6-only).

3. Apply Entity Framework Core migrations locally before deploying the API stack:

```powershell
cd student-flea-market-be
$env:ConnectionStrings__DefaultConnection = "<session pooler connection string>"
dotnet ef database update --project .\StudentFleaMarket.Infrastructure --startup-project .\StudentFleaMarket.API
```

> **Note:** Remember to unset `$env:ConnectionStrings__DefaultConnection` when switching back to local development or passing secrets through SSM.

---

### 4. Validate Repository & SAM Templates

Open a PowerShell terminal at the root of the **Student Flea Market** backend deployment workspace and validate the core templates:

```powershell
sam validate --lint --template-file .\aws\iac\media-pipeline.yaml
sam validate --lint --template-file .\aws\iac\api.yaml
```

All later deployment commands run from this repository root.
