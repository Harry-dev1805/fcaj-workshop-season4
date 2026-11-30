---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10: Data Engineering (Glue, Athena) & Generative AI with Amazon Bedrock

### Week 10 Objectives:

* Understand serverless Data Lake architectures on Amazon S3 with AWS Glue and Amazon Athena.
* Explore streaming ingestion fundamentals using Amazon Kinesis Data Streams and Amazon Data Firehose.
* Learn how to build Generative AI-powered backend features using Amazon Bedrock and AWS SDKs.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study S3 Data Lake layering (Raw / Processed / Curated zones) and Apache Parquet columnar storage <br> - Learn AWS Glue components: Data Catalog, Glue Crawlers (schema inference), and PySpark Glue ETL Jobs | 16/11/2026 | 16/11/2026 | <https://000035.awsfcaj.com/> <br> <https://docs.aws.amazon.com/glue/> |
| 3 | - Learn Amazon Athena: Serverless interactive SQL queries over S3, Partitioning & Compression to minimize data scanned <br> - Study real-time streaming pipelines with Amazon Kinesis Data Streams and Amazon Data Firehose to S3 | 17/11/2026 | 17/11/2026 | <https://000106.awsfcaj.com/> <br> <https://docs.aws.amazon.com/athena/> <br> <https://docs.aws.amazon.com/firehose/> |
| 4 | - Study Generative AI on AWS with Amazon Bedrock: Foundation Models (Claude, Nova, Titan), Converse API, Token pricing <br> - Learn RAG (Retrieval-Augmented Generation) with Bedrock Knowledge Bases & Amazon Bedrock Guardrails | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 5 | - Practice calling Amazon Bedrock Converse API from a Python (`boto3`) / Node.js AWS Lambda backend handler <br> - Implement structured JSON prompt outputs, error/throttling retries, and basic token usage logging | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 6 | - **Practice:** Build an end-to-end mini analytics pipeline: ingest sample JSON telemetry into S3, run Glue Crawler + Glue ETL conversion to Parquet, query via Athena, and expose summary metrics via Lambda API | 20/11/2026 | 20/11/2026 | <https://000070.awsfcaj.com/> <br> <https://000106.awsfcaj.com/> |

### Week 10 Achievements:

* Understood how to organize a cost-effective S3 Data Lake and automate schema discovery with AWS Glue Crawlers.
* Reduced Athena query scan size and execution cost by converting raw JSON records into partitioned Parquet files.
* Gained hands-on experience invoking Foundation Models securely via Amazon Bedrock Converse API inside serverless Lambda backends.
* Understood RAG architecture with Bedrock Knowledge Bases and safety filtering via Bedrock Guardrails for production AI applications.
