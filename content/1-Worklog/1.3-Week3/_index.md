---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3: Load Balancing, Auto Scaling, Route 53 & CloudFront

### Week 3 Objectives:

* Build highly available and fault-tolerant web/backend architectures using Elastic Load Balancing (ELB) and EC2 Auto Scaling.
* Understand DNS management and global traffic routing strategies with Amazon Route 53.
* Accelerate content delivery and enforce HTTPS at the edge using Amazon CloudFront and AWS Certificate Manager (ACM).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Elastic Load Balancing types: Application Load Balancer (L7), Network Load Balancer (L4), Gateway Load Balancer <br> - Configure Target Groups, Health Checks, Listeners, and Path/Host-based Routing rules | 28/09/2026 | 28/09/2026 | <https://000101.awsfcaj.com/> <br> <https://docs.aws.amazon.com/elasticloadbalancing/> |
| 3 | - Learn EC2 Auto Scaling: Launch Templates, Auto Scaling Groups (ASG), Desired/Min/Max capacity <br> - Study scaling policies (Target Tracking, Step, Scheduled) and Health Check Grace Period | 29/09/2026 | 29/09/2026 | <https://000006.awsfcaj.com/> <br> <https://docs.aws.amazon.com/autoscaling/> |
| 4 | - **Practice:** Deploy an Application Load Balancer in public subnets routing traffic to an ASG of EC2 backend servers in private subnets <br> - Simulate instance termination and CPU stress tests to verify automatic healing and scale-out | 30/09/2026 | 30/09/2026 | <https://000006.awsfcaj.com/> |
| 5 | - Study Amazon Route 53: Public/Private Hosted Zones, Alias vs CNAME records, Health Checks, and Routing Policies (Simple, Weighted, Latency, Failover, Geolocation) <br> - Learn SSL/TLS certificate provisioning and auto-renewal with AWS Certificate Manager (ACM) | 01/10/2026 | 01/10/2026 | <https://000010.awsfcaj.com/> <br> <https://docs.aws.amazon.com/route53/> |
| 6 | - Study Amazon CloudFront: Distributions, Edge Locations, Origins (ALB & S3), Cache Policies, TTL, Invalidations, and Origin Access Control (OAC) <br> - **Practice:** Configure CloudFront in front of ALB/S3 and verify caching headers (`X-Cache: Hit/Miss`) | 02/10/2026 | 02/10/2026 | <https://000094.awsfcaj.com/> <br> <https://docs.aws.amazon.com/cloudfront/> |

### Week 3 Achievements:

* Built a resilient Multi-AZ backend tier behind an ALB where backend EC2 instances remain completely private inside private subnets while only the ALB receives external HTTP/HTTPS traffic.
* Verified self-healing and elastic scaling behavior by terminating an instance and running load tests against the Auto Scaling Group.
* Mastered the difference between Route 53 Alias records and CNAMEs at the zone apex, plus routing policies for failover and multi-region latency optimization.
* Understood how CloudFront reduces origin load, enforces HTTPS via ACM certificates, and secures private origins with OAC and custom origin headers.
