---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5: Relational & NoSQL Databases (RDS, Aurora, DynamoDB, ElastiCache)

### Week 5 Objectives:

* Understand managed relational databases on AWS (Amazon RDS & Amazon Aurora) including Multi-AZ high availability and Read Replicas.
* Master Amazon DynamoDB NoSQL modeling, partition/sort keys, indexes (GSI/LSI), and capacity modes.
* Apply in-memory caching strategies with Amazon ElastiCache and connection pooling with RDS Proxy.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Amazon RDS fundamentals: PostgreSQL/MySQL engines, DB Subnet Groups, Parameter Groups <br> - Compare Multi-AZ (synchronous HA failover) vs Read Replicas (asynchronous read scaling), Automated Backups & Snapshots | 12/10/2026 | 12/10/2026 | <https://000005.awsfcaj.com/> <br> <https://docs.aws.amazon.com/rds/> |
| 3 | - Learn Amazon Aurora architecture: 6-way distributed storage across 3 AZs, Aurora Serverless v2, Global Databases <br> - Study RDS Proxy for connection pooling in high-concurrency serverless backends | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/> |
| 4 | - Study Amazon DynamoDB: Partition Keys & Sort Keys, Provisioned (RCU/WCU) vs On-Demand mode, LSI vs GSI, DynamoDB Streams, TTL <br> - Practice single-table design patterns and conditional writes | 14/10/2026 | 14/10/2026 | <https://000060.awsfcaj.com/> <br> <https://docs.aws.amazon.com/dynamodb/> |
| 5 | - Explore Amazon ElastiCache (Redis/Valkey vs Memcached): Cache-Aside & Write-Through strategies, TTL eviction, session caching <br> - Overview of AWS Database Migration Service (DMS) for heterogeneous migrations | 15/10/2026 | 15/10/2026 | <https://000061.awsfcaj.com/> <br> <https://000043.awsfcaj.com/> <br> <https://docs.aws.amazon.com/elasticache/> |
| 6 | - **Practice:** Deploy RDS PostgreSQL inside private subnets with strict Security Group rules <br> - Connect via SSM port-forwarding/EC2 backend, create a DynamoDB table with a GSI, and test CRUD queries using AWS CLI & SDK | 16/10/2026 | 16/10/2026 | <https://000005.awsfcaj.com/> <br> <https://000060.awsfcaj.com/> |

### Week 5 Achievements:

* Provisioned a private-subnet Amazon RDS PostgreSQL instance isolated from public internet access and tested secure backend connectivity.
* Clarified architectural trade-offs between Multi-AZ failover and Read Replicas, plus why RDS Proxy prevents connection exhaustion for Lambda workloads.
* Designed DynamoDB key schemas and Global Secondary Indexes (GSI) to support query-driven access patterns without expensive full-table scans.
* Understood how ElastiCache reduces database read latency and protects RDS from traffic spikes using Cache-Aside caching.
