---
title: "Blogs Posted"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section presents the three technical articles written and shared with the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community, covering the full lifecycle of enterprise Generative AI systems on AWS from designing an internal RAG chatbot, governing AI agent tool calls with MCP, to codifying the infrastructure with Terraform and GitOps.

### [Blog 1 - RAG Chatbot on AWS: Querying Internal Documents with Source Citations](3.1-blog1/)
Introduces a production - ready RAG chatbot architecture built on Amazon Bedrock Knowledge Bases. The article walks through the automated ingestion pipeline (`S3` → `EventBridge` → `Lambda` → `StartIngestionJob` → vector store), the end-to-end Q&A flow (`CloudFront` + `AWS WAF` → `API Gateway` → `Lambda` → `RetrieveAndGenerate` → `DynamoDB`), `sessionId` conversation continuity, Cognito backed document access filtering, and operational considerations across IAM, KMS, CloudWatch, CloudTrail data events, and AWS Budgets.

### [Blog 2 - Connecting MCP Tools for Enterprise AI Agents on AWS: Which Pattern Fits Best?](3.2-blog2/)
Explores how to move from document Q&A to enterprise action execution using the Model Context Protocol (MCP) and Amazon Bedrock AgentCore Gateway. The post separates the tool layer from the agent layer, compares three agent integration approaches (**Bedrock Agents with `RETURN_CONTROL`**, **Responses API server-side tool use**, and **custom agents on AgentCore Runtime**), and details inbound/outbound authentication, Cedar-based `AgentCore Policy` enforcement (`ENFORCE` vs `LOG_ONLY`), and rollout best practices.

### [Blog 3 - Building a RAG Chatbot on AWS with Terraform: From Architecture Diagram to Repeatable Infrastructure](3.3-blog3/)
Translates the RAG chatbot architecture from Blog 1 into modular Infrastructure as Code using Terraform across six cohesive modules (`storage`, `knowledge-base`, `ingestion`, `chat-api`, `edge`, `observability`). It covers S3 remote state with `use_lockfile`, GitHub Actions CI/CD using temporary AWS OIDC credentials, role separation between `plan` and `apply`, RAG-specific gotchas (embedding dimensions, batch ingestion deduplication, `us-east-1` WAF scope for CloudFront), and periodic drift detection.
