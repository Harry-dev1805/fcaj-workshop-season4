---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6: Serverless Backend with Lambda, API Gateway, Cognito & Step Functions

### Week 6 Objectives:

* Understand Serverless compute execution internals and performance tuning in AWS Lambda.
* Design secure, scalable REST/HTTP APIs using Amazon API Gateway and Amazon Cognito authentication.
* Orchestrate multi-step backend workflows reliably using AWS Step Functions.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study AWS Lambda architecture: microVM lifecycle, Cold Start vs Warm Start, Memory-to-vCPU scaling, Timeout, Lambda Layers, Provisioned Concurrency <br> - Configure least-privilege Lambda Execution Roles and environment variables | 19/10/2026 | 19/10/2026 | <https://000022.awsfcaj.com/> <br> <https://docs.aws.amazon.com/lambda/> |
| 3 | - Learn Amazon API Gateway: REST API vs HTTP API, Lambda Proxy Integration, Stage/Deployment lifecycle, Throttling, CORS, Request Validation <br> - Compare public Edge/Regional endpoints vs Private APIs | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 4 | - Study Amazon Cognito: User Pools (sign-up/sign-in, MFA, JWT ID/Access/Refresh tokens, OAuth 2.0) vs Identity Pools (temporary IAM credentials) <br> - Configure API Gateway JWT/Cognito Authorizers to protect backend endpoints | 21/10/2026 | 21/10/2026 | <https://000081.awsfcaj.com/> <br> <https://docs.aws.amazon.com/cognito/> |
| 5 | - **Practice:** Build a Serverless CRUD Backend API using API Gateway + Lambda (Python/Node.js) + DynamoDB <br> - Integrate Amazon Cognito User Pool authentication and verify protected API routes using Postman/`curl` with JWT Bearer tokens | 22/10/2026 | 22/10/2026 | <https://000133.awsfcaj.com/> <br> <https://000078.awsfcaj.com/> |
| 6 | - Study AWS Step Functions: ASL (Amazon States Language), Standard vs Express Workflows, Task/Choice/Parallel/Map states, Retry & Catch error handling <br> - Build a sample multi-step order/job workflow orchestrating Lambda and DynamoDB | 23/10/2026 | 23/10/2026 | <https://000047.awsfcaj.com/> <br> <https://docs.aws.amazon.com/step-functions/> |

### Week 6 Achievements:

* Built and tested a production-pattern Serverless CRUD REST API powered by API Gateway, Lambda, and DynamoDB without managing any EC2 servers.
* Secured API routes end-to-end with Amazon Cognito User Pools and JWT Authorizers, validating token claims inside Lambda handlers.
* Learned how to minimize Lambda cold starts (package size reduction, SDK client reuse outside the handler, appropriate memory allocation).
* Orchestrated stateful backend business flows with AWS Step Functions, including automatic exponential-backoff retries and fallback `Catch` error paths.
