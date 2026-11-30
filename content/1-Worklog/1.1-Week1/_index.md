---
title: "Week 1 Worklog"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1: Cloud Fundamentals, AWS Global Infrastructure, CLI & EC2 Basics

### Week 1 Objectives:

* Onboard with mentors and fellow interns in the First Cloud AI Journey (FCAJ) 2026 cohort.
* Understand core Cloud Computing concepts, the AWS Shared Responsibility Model, and AWS Global Infrastructure.
* Set up and secure an AWS account, install AWS CLI v2, and practice managing resources from both Console and CLI.
* Deploy, connect to, and manage Amazon EC2 instances and Amazon EBS volumes.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Onboarding session with FCAJ mentors and teammates <br> - Review internship rules, learning roadmap, Git/Markdown/Hugo report workflow <br> - Study Cloud Computing models (IaaS, PaaS, SaaS) & Shared Responsibility Model | 14/09/2026 | 14/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Explore AWS Global Infrastructure (Regions, Availability Zones, Edge Locations, Local Zones) <br> - Overview of core AWS service categories: Compute, Storage, Networking, Database, Security | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> <br> <https://docs.aws.amazon.com/> |
| 4 | - Configure AWS account security: root MFA, billing alarm / AWS Budgets alert ($5 threshold) <br> - **Practice:** Install AWS CLI v2, configure credentials (`aws configure`), verify identity with `aws sts get-caller-identity` | 16/09/2026 | 16/09/2026 | <https://000007.awsfcaj.com/> <br> <https://000011.awsfcaj.com/> <br> <https://docs.aws.amazon.com/cli/> |
| 5 | - Study Amazon EC2 fundamentals: AMI, Instance Types (T/M/C/R families), Key Pairs, Security Groups, User Data, Elastic IP <br> - Learn EBS volume types (`gp3`, `io2`) and snapshot lifecycle | 17/09/2026 | 17/09/2026 | <https://000004.awsfcaj.com/> |
| 6 | - **Practice:** Launch Amazon Linux EC2 instance, connect via SSH and EC2 Instance Connect <br> - Install Nginx via User Data, attach/format/mount a secondary EBS volume, snapshot it, and terminate lab resources | 18/09/2026 | 18/09/2026 | <https://000004.awsfcaj.com/> |

### Week 1 Achievements:

* Completed FCAJ onboarding and understood the 12-week backend & cloud architecture learning track.
* Secured the AWS account with MFA and configured AWS Budgets alerts to prevent unexpected Free Tier charges.
* Installed and verified AWS CLI v2 locally, practicing basic CLI operations (`aws ec2 describe-regions`, `aws ec2 describe-instances`, `aws ec2 create-key-pair`).
* Launched and accessed EC2 instances via SSH, automated initial setup with User Data, attached and mounted an extra EBS volume (`mkfs`, `mount`), and cleaned up all lab resources cleanly.
