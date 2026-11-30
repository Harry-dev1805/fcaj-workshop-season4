---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2: IAM Security Foundations & Amazon VPC Networking

### Week 2 Objectives:

* Master AWS Identity and Access Management (IAM) concepts and apply the Principle of Least Privilege.
* Design and configure isolated virtual networks with Amazon VPC (CIDR, Subnets, Route Tables, IGW, NAT).
* Distinguish Security Groups vs Network ACLs and practice secure private-instance access via Session Manager.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study IAM entities: Users, Groups, Roles, Identity-based vs Resource-based Policies, STS temporary credentials <br> - Practice reading/writing JSON IAM policies and testing permissions with IAM Policy Simulator | 21/09/2026 | 21/09/2026 | <https://000002.awsfcaj.com/> <br> <https://docs.aws.amazon.com/iam/> |
| 3 | - Learn Amazon VPC architecture: IPv4 CIDR calculation, Public vs Private Subnets across Multi-AZ <br> - Understand Internet Gateway (IGW), NAT Gateway, and Route Table longest-prefix matching | 22/09/2026 | 22/09/2026 | <https://000003.awsfcaj.com/> |
| 4 | - Compare Security Groups (stateful) vs Network ACLs (stateless) <br> - Study secure remote access patterns: Bastion Host vs AWS Systems Manager (SSM) Session Manager without opening port 22 | 23/09/2026 | 23/09/2026 | <https://000058.awsfcaj.com/> <br> <https://docs.aws.amazon.com/vpc/> |
| 5 | - **Practice:** Build a custom VPC (`10.0.0.0/16`) with 2 Public Subnets and 2 Private Subnets across 2 AZs <br> - Configure IGW, NAT Gateway, Route Tables, and attach an IAM Instance Profile to connect to private EC2 via SSM Session Manager | 24/09/2026 | 24/09/2026 | <https://000003.awsfcaj.com/> <br> <https://000058.awsfcaj.com/> |
| 6 | - Explore VPC Peering, Transit Gateway concepts, VPC Flow Logs, and AWS PrivateLink / VPC Endpoints (Gateway vs Interface) <br> - Verify private subnet outbound/S3 traffic routing and clean up NAT Gateway & EIPs | 25/09/2026 | 25/09/2026 | <https://000111.awsfcaj.com/> <br> <https://docs.aws.amazon.com/vpc/> |

### Week 2 Achievements:

* Understood IAM policy evaluation logic (`Explicit Deny > Explicit Allow > Implicit Deny`) and replaced root usage with least-privilege IAM users/roles.
* Designed a production-style Multi-AZ VPC topology with properly sized CIDR blocks and separated public/private tiers.
* Accessed private EC2 instances securely using SSM Session Manager without exposing public IPs or SSH ports to the internet.
* Understood how Gateway Endpoints (for S3/DynamoDB) and Interface Endpoints (PrivateLink) keep traffic off the public internet and reduce NAT data processing costs.
