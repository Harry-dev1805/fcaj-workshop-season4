---
title: "Self-Assessment"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship at **Amazon Web Services Vietnam Co., Ltd.** (**First Cloud AI Journey 2026** program) from **14/09/2026** to **14/12/2026**, I had the opportunity to step beyond university coursework and gain hands-on experience in how systems are built and operated in a real-world working environment.

Previously, my school projects were relatively rudimentary built without using any AWS cloud storage or cloud infrastructure. Through this internship and by building **Student Flea Market** - a secondhand marketplace for students with a **Next.js** frontend, an **ASP.NET Core** backend, and serverless/containerized infrastructure on **AWS**. I significantly upgraded my mindset around building an **enterprise-grade project**, from architecture design and Infrastructure as Code to deployment, security, monitoring, and cost optimization.

Alongside this, my **full-stack development** skills improved substantially, while I learned **practical ways to apply AI** (structuring clear context and independently verifying outputs instead of relying on it passively) as well as **how to manage and coordinate a team** (breaking down tasks, maintaining Git conventions, aligning APIs, and conducting reviews together with the team). In particular, after early trial and error experiments with cloud resources, I learned how to **use AWS reasonably and cost-effectively**, choosing the right services for each workload, applying least-privilege IAM, automating stack provisioning/teardown, and tracking spend closely through AWS Budgets.

In terms of work ethic, I always maintained a strong sense of responsibility toward assigned tasks, complied with workplace regulations, and actively communicated with mentors and teammates to improve overall effectiveness.

### Technologies applied in the project

| Area | Technologies | What I accomplished |
| --- | --- | --- |
| **Frontend** | Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, Zustand, React Hook Form, Zod | Built a responsive marketplace UI, managed server/client state, validated forms, configured static export, and deployed on Vercel. |
| **Backend** | ASP.NET Core 8, Entity Framework Core, Npgsql, JWT, FluentValidation, Mapster, Serilog, SignalR | Structured the solution with Clean Architecture (API, Application, Domain, Infrastructure); implemented JWT + refresh tokens, email OTP, Google sign-in, realtime chat, and automated tests. |
| **Database** | PostgreSQL on Supabase | Designed the relational data model, ran EF Core migrations, connected Lambda through the transaction pooler, and backed up data with `pg_dump`. |
| **Compute & API** | AWS Lambda, Amazon API Gateway (HTTP API) | Hosted the .NET API serverlessly on Lambda and configured CORS and throttling. |
| **Media** | Amazon S3, ImageProcessor Lambda (Magick.NET), Amazon CloudFront (OAC) | Implemented direct uploads with presigned URLs, event-driven WebP conversion, and CDN delivery from a private S3 bucket. |
| **Security** | AWS WAF, SSM Parameter Store + KMS, IAM, IAM Access Analyzer, AWS CloudTrail | Placed the API behind CloudFront + WAF with an origin-verify header, stored secrets in SecureString, applied least privilege, and enabled audit logging. |
| **Monitoring** | Amazon CloudWatch, Amazon SNS, Amazon SQS | Set up structured logs, alarms for errors/throttles/duration, a dead-letter/failure queue for image processing, and email alerts. |
| **Containers** | Amazon ECS Fargate, Application Load Balancer, Amazon ECR, AWS CodeBuild, Docker | Ran the SignalR realtime hub on ARM64 Fargate, built container images via CodeBuild, and restricted ALB ingress to CloudFront traffic only. |
| **IaC & DevOps** | AWS SAM, AWS CloudFormation, LocalStack, PowerShell, Git/GitHub | Authored media, API, WAF, realtime, and build stacks; emulated S3/Lambda locally with LocalStack; scripted repeatable deploy and teardown flows. |
| **Cost** | AWS Budgets, Cost Explorer | Tracked the $170 credit, chose Vercel/Supabase over Amplify/RDS, and enabled the realtime stack only for demos. |

To objectively reflect on my internship period, I evaluate myself based on the following criteria:

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | Understanding of enterprise architecture, full-stack development, and practical AWS usage | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | Absorbing new cloud/AI concepts quickly and turning trial-and-error into working solutions | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Taking initiative to research, experiment, and resolve blockers without waiting to be asked | ✅ | ☐ | ☐ |
| 4 | **Sense of responsibility** | Completing assigned modules on time, cleaning up cloud resources, and ensuring quality | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Adhering to schedules, engineering workflows, and cost/security guardrails | ☐ | ✅ | ☐ |
| 6 | **Progressive mindset** | Welcoming feedback from mentors/teammates and refining architecture after early mistakes | ✅ | ☐ | ☐ |
| 7 | **Communication** | Presenting architecture decisions, documenting worklogs/events, and aligning with teammates | ☐ | ✅ | ☐ |
| 8 | **Teamwork & management** | Coordinating tasks across frontend/backend/cloud tracks and keeping team workflows organized | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Respecting mentors, colleagues, and workplace standards | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | Diagnosing production-like issues (caching, permissions, timeouts, cost) systematically | ✅ | ☐ | ☐ |
| 11 | **Contribution to project/team** | Delivering full-stack features, AWS IaC automation, and practical AI-assisted workflows | ✅ | ☐ | ☐ |
| 12 | **Overall** | General evaluation of the entire 3-month internship period | ✅ | ☐ | ☐ |

### Needs Improvement

* Maintain strict discipline around AWS resource hygiene, budget alerts, and automated stack teardown so experimental deployments never incur unintended costs.
* Continue sharpening system-design and debugging depth for distributed cloud services while independently validating AI-assisted code and configurations.
* Further improve time estimation, sprint planning, and concise technical communication when leading or coordinating team tasks.
