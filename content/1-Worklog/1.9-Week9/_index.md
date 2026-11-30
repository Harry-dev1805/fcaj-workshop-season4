---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9: Observability, Cloud Security & Well-Architected Cost Optimization

### Week 9 Objectives:

* Implement full-stack observability across backend workloads using Amazon CloudWatch, AWS X-Ray, and AWS CloudTrail.
* Secure secrets, encryption keys, and public APIs using KMS, Secrets Manager, Parameter Store, and AWS WAF.
* Apply the 6 pillars of the AWS Well-Architected Framework and cost-optimization tools in real projects.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Amazon CloudWatch: Metrics, Custom Metrics & Embedded Metric Format (EMF), Log Groups, CloudWatch Logs Insights queries, Dashboards, Metric/Composite Alarms <br> - Configure SNS email/Slack notifications when API 5xx errors or latency spike | 09/11/2026 | 09/11/2026 | <https://000008.awsfcaj.com/> <br> <https://docs.aws.amazon.com/cloudwatch/> |
| 3 | - Learn Distributed Tracing with AWS X-Ray (Traces, Segments, Subsegments, Service Map) for Lambda/API Gateway/DynamoDB <br> - Study AWS CloudTrail (Management Events vs Data Events, Event History, S3 audit trail) for governance & troubleshooting | 10/11/2026 | 10/11/2026 | <https://000140.awsfcaj.com/> <br> <https://docs.aws.amazon.com/xray/> <br> <https://docs.aws.amazon.com/cloudtrail/> |
| 4 | - Study AWS KMS (Symmetric/Asymmetric KMS Keys, envelope encryption, key policies) and Secrets Management (AWS Secrets Manager auto-rotation vs SSM Parameter Store) <br> - Overview of AWS WAF (Managed Rules, Rate Limiting), Amazon GuardDuty, and AWS Security Hub | 11/11/2026 | 11/11/2026 | <https://000033.awsfcaj.com/> <br> <https://000096.awsfcaj.com/> <br> <https://000026.awsfcaj.com/> <br> <https://docs.aws.amazon.com/kms/> <br> <https://docs.aws.amazon.com/secretsmanager/> |
| 5 | - Review the 6 Pillars of the AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) <br> - Explore AWS Cost Explorer, AWS Budgets, Trusted Advisor, and Compute Savings Plans | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| 6 | - **Practice:** Enable structured JSON logging + X-Ray active tracing on a Lambda API, run CloudWatch Logs Insights queries to inspect P95 latency <br> - Store database/API secrets in Secrets Manager and attach an AWS WAF Web ACL with rate-limiting rules | 13/11/2026 | 13/11/2026 | <https://000036.awsfcaj.com/> <br> <https://000096.awsfcaj.com/> <br> <https://000026.awsfcaj.com/> |

### Week 9 Achievements:

* Built actionable CloudWatch Dashboards and Alarms alongside structured JSON logs queried efficiently via CloudWatch Logs Insights.
* Traced end-to-end request bottlenecks across API Gateway, Lambda, and downstream databases using AWS X-Ray Service Maps.
* Eliminated hardcoded credentials by integrating AWS Secrets Manager and SSM Parameter Store with KMS encryption.
* Applied Well-Architected best practices and AWS Cost Explorer checks to identify idle resources, right-size compute, and enforce WAF rate protection.
