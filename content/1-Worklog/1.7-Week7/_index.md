---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7: Event-Driven Messaging (SQS, SNS, EventBridge) & Containers (Docker, ECR, ECS)

### Week 7 Objectives:

* Design loosely coupled, resilient event-driven backend architectures using SQS, SNS, and EventBridge.
* Containerize backend applications with Docker and manage container images securely in Amazon ECR.
* Deploy and scale containerized microservices on Amazon ECS with AWS Fargate.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Amazon SQS (Standard vs FIFO queues, Visibility Timeout, Long Polling, Dead-Letter Queues) and Amazon SNS (Pub/Sub fan-out to SQS/Lambda/Email) <br> - Design reliable asynchronous background job queues with idempotent consumers | 26/10/2026 | 26/10/2026 | <https://000077.awsfcaj.com/> <br> <https://docs.aws.amazon.com/sqs/> |
| 3 | - Learn Amazon EventBridge: Default vs Custom Event Buses, Event Patterns, Content-based filtering, EventBridge Pipes, and EventBridge Scheduler <br> - Compare SNS+SQS Fan-out vs EventBridge routing for microservices | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 4 | - Review Docker containerization best practices: multi-stage `Dockerfile`, `.dockerignore`, non-root users, image layer caching <br> - **Practice:** Build a lightweight backend API container image, push it to a private Amazon ECR repository, and enable ECR vulnerability scanning | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/ecr/> |
| 5 | - Study Amazon ECS & AWS Fargate: Clusters, Task Definitions, Services, Task Role vs Task Execution Role, ALB Target Group integration, Service Auto Scaling <br> - Compare EC2 launch type vs Fargate serverless containers vs Amazon EKS overview | 29/10/2026 | 29/10/2026 | <https://000016.awsfcaj.com/> <br> <https://docs.aws.amazon.com/ecs/> |
| 6 | - **Practice:** Deploy the containerized backend service from ECR onto ECS Fargate behind an ALB <br> - Connect an SQS queue + Dead-Letter Queue (DLQ) triggered by API requests and processed asynchronously by a Lambda worker | 30/10/2026 | 30/10/2026 | <https://000067.awsfcaj.com/> <br> <https://000083.awsfcaj.com/> |

### Week 7 Achievements:

* Decoupled heavy asynchronous tasks from synchronous HTTP APIs using SQS queues, Visibility Timeouts, and Dead-Letter Queues (DLQ) to prevent message loss.
* Understood the SNS-to-SQS fan-out pattern and EventBridge schema/pattern filtering for building extensible event-driven systems.
* Built optimized multi-stage Docker images and stored them securely in private Amazon ECR repositories.
* Successfully deployed a containerized backend microservice on AWS Fargate behind an Application Load Balancer without managing underlying EC2 hosts.
