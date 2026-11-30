---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11: Capstone Implementation, End-to-End Integration & Load Testing

### Week 11 Objectives:

* Finalize the capstone cloud architecture, cost estimation, and Infrastructure as Code modules.
* Implement and integrate core backend services, authentication, storage, and monitoring end-to-end.
* Conduct security hardening, load testing, failure simulation, and performance/cost optimization.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Finalize capstone architecture diagram, database schema, REST API contracts, and IAM least-privilege boundaries <br> - Validate monthly infrastructure cost estimate using AWS Pricing Calculator | 23/11/2026 | 23/11/2026 | <https://calculator.aws/> <br> <https://docs.aws.amazon.com/wellarchitected/> |
| 3 | - Provision core AWS resources using Infrastructure as Code (AWS CDK / CloudFormation) <br> - Implement backend API endpoints, database persistence, Cognito authentication, and async worker integration | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/cdk/> |
| 4 | - Perform end-to-end integration testing between frontend, API Gateway/ALB, backend compute, and storage/database layers <br> - Harden security: tighten CORS & Security Groups, move secrets to Secrets Manager, verify private subnet isolation | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsfcaj.com/3-optimize/> |
| 5 | - Run load & latency tests against key API endpoints; monitor CloudWatch metrics, X-Ray traces, and DynamoDB/RDS utilization <br> - Simulate edge failure cases (invalid JWTs, payload validation errors, SQS DLQ retries) and tune timeouts/memory | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| 6 | - Resolve integration bugs discovered during stress testing and verify CloudWatch Alarms trigger properly <br> - Conduct a billing/cost audit in AWS Cost Explorer and prepare staging environment for pre-demo review | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/cost-management/> |

### Week 11 Achievements:

* Deployed a complete, reproducible cloud backend environment via Infrastructure as Code with verified IAM least-privilege policies.
* Completed full end-to-end integration across authentication, API routing, persistence, and asynchronous processing layers.
* Identified and resolved latency bottlenecks and error-handling edge cases using CloudWatch Logs Insights and X-Ray traces.
* Confirmed cost efficiency against AWS Pricing Calculator estimates and prepared a stable staging environment for Week 12 evaluation.
