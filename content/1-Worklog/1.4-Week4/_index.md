---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4: AWS Storage Services (S3, EBS, EFS) & Hybrid Connectivity

### Week 4 Objectives:

* Master Amazon S3 object storage features, storage tiers, lifecycle automation, and security controls.
* Compare AWS block storage (EBS), shared file storage (EFS), and object storage (S3) for backend workloads.
* Understand hybrid networking options (Site-to-Site VPN, Direct Connect) and S3 replication strategies.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Amazon S3 core concepts: Buckets, Keys, Object Metadata, Consistency model, Versioning <br> - Compare S3 Storage Classes (Standard, Standard-IA, One Zone-IA, Intelligent-Tiering, Glacier Instant/Flexible/Deep Archive) and Lifecycle Policies | 05/10/2026 | 05/10/2026 | <https://000057.awsfcaj.com/> <br> <https://docs.aws.amazon.com/s3/> |
| 3 | - Deep dive into S3 Security: Bucket Policies, Block Public Access, Presigned URLs, CORS configuration, Server-Side Encryption (`SSE-S3`, `SSE-KMS`) <br> - Practice uploading/syncing assets and generating Presigned URLs via AWS CLI & SDK | 06/10/2026 | 06/10/2026 | <https://000069.awsfcaj.com/> <br> <https://docs.aws.amazon.com/s3/> |
| 4 | - Compare Amazon EBS (single-AZ block), Amazon EFS (Multi-AZ POSIX NFS), and Instance Store (ephemeral) <br> - **Practice:** Create an EFS file system and mount it simultaneously onto two EC2 instances in different AZs to share uploaded files | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/efs/> |
| 5 | - Study S3 Cross-Region Replication (CRR) & Same-Region Replication (SRR), S3 Event Notifications <br> - Review Hybrid Connectivity options: AWS Site-to-Site VPN, AWS Direct Connect, and AWS Storage Gateway | 08/10/2026 | 08/10/2026 | <https://000024.awsfcaj.com/> <br> <https://cloudjourney.awsfcaj.com/> |
| 6 | - **Practice:** Host a static web frontend on private S3 fronted by CloudFront OAC <br> - Configure S3 Lifecycle transition/expiration rules and verify automated object archival & cleanup | 09/10/2026 | 09/10/2026 | <https://000057.awsfcaj.com/> <br> <https://000094.awsfcaj.com/> |

### Week 4 Achievements:

* Designed cost-efficient S3 storage strategies using Versioning + Lifecycle rules to automatically transition older logs/assets to cheaper storage classes.
* Implemented secure file upload/download flows using S3 Presigned URLs and strict Bucket Policies without making buckets public.
* Successfully mounted an Amazon EFS shared filesystem across multiple AZs and verified real-time concurrent file synchronization between backend instances.
* Built a secure static website hosting setup (private S3 + CloudFront OAC) and clearly understood when to choose S3 vs EBS vs EFS for backend applications.
