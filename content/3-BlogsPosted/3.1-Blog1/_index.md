---
title: "Blog 1 - RAG Chatbot on AWS"
date: 2026-11-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# RAG Chatbot on AWS: Querying Internal Documents with Source Citations

> *"Where is the business travel expense reimbursement procedure?"*  
> *"Are probationary employees eligible for paid leave?"*  
> *"Is this guideline still in effect?"*

The answers already exist somewhere inside the company. Yet to answer a single question, employees still have to search across multiple PDF files, dig through wiki pages, verify document versions, and ping the right person in charge.

This is an ideal use case to start with a RAG chatbot on Amazon Bedrock. Below is the production architecture I built from document ingestion to delivering cited answers to users along with key considerations before rolling it out internally.

### Architecture Diagram

![RAG Chatbot Architecture on AWS](/images/3-BlogsPosted/ai-rag-aws-v2.png)

<!-- Placeholder: add post screenshot image when uploaded -->

### 1. How Does RAG Work?

**RAG** stands for **Retrieval-Augmented Generation**, combining information retrieval with response generation.

When a user asks a question, the system retrieves relevant document chunks and supplies them to the foundation model as context. The model synthesizes the response from that grounded context, and the application displays the source citations so users can verify the answer.

For example, when asked about travel expenses, the chatbot searches the company's travel reimbursement policy. Whenever a policy changes, you simply update the source file and re-sync the knowledge base there is no need to retrain the model for every policy edit.

However, RAG can still produce wrong answers if it retrieves the wrong document, pulls an outdated version, or over-interprets limited context. Displaying source citations lets employees double-check the answer directly.

### 2. Document Ingestion Flow (Steps A1-A5 in the Diagram)

Administrators upload approved documents to **Amazon S3**. Content living in wikis should be exported or synced into supported formats before entering this pipeline.

Once event notifications are configured, S3 emits an object created event to **Amazon EventBridge**, which triggers an **AWS Lambda** function to call `StartIngestionJob`, starting synchronization into **Amazon Bedrock Knowledge Base**.

Based on the configured chunking and embedding settings, the service parses the documents, splits them into smaller chunks, and generates embeddings numerical vector representations used for semantic search.

Those vectors are stored in a vector store such as **S3 Vectors** or **Amazon OpenSearch Serverless**, as shown in the diagram.

Two practical notes to keep in mind:

* Uploading a file to S3 does not immediately make it searchable by the chatbot always verify the ingestion job result.
* `StartIngestionJob` synchronizes the entire data source. When multiple files are updated at once, debounce/batch events and handle cases where an ingestion job is already running.

Right at data preparation time, attach metadata such as department, effective date, and access scope. This metadata becomes essential for selecting the right documents during Q&A.

### 3. Q&A Flow (Steps 1-8 in the Diagram)

Employees sign in and submit questions through the web interface. **Amazon CloudFront** serves the frontend, while **AWS WAF** enforces configured security rules.

**Amazon API Gateway** authenticates the request and forwards it to **AWS Lambda**. The backend identifies the user, checks session ownership, and determines which documents the user is permitted to read.

Lambda calls `RetrieveAndGenerate`. Amazon Bedrock retrieves relevant chunks within the allowed scope, supplies context to the LLM, and returns the generated answer alongside source citations.

The application persists conversation history in **Amazon DynamoDB** and displays both the response and the cited sources for verification.

For follow-up questions like *"What about probationary employees?"*, the backend must maintain the right conversation context. `RetrieveAndGenerate` generates a `sessionId` on the first call; the backend saves and reuses that `sessionId` for subsequent turns in the same conversation.

Merely storing chat history in DynamoDB is not enough for the model to automatically remember prior turns.

### 4. Once Signed In, Should Users Read Every Document?

This access-control boundary must be explicitly designed before opening the chatbot to multiple teams.

**Amazon Cognito** verifies *who* the user is, while the backend still decides *which documents* that user is authorized to access.

For instance, all employees may read the general leave policy, whereas compensation documents are restricted to authorized groups. Retrieval filters must be constructed from the verified identity on the backend never allow clients to pick access scopes via unverified browser parameters.

Both the synthesized text and the raw citation snippets/paths must be checked. If an answer is filtered but the citation panel exposes restricted excerpts or paths, authorization is still incomplete.

**Bedrock Guardrails** helps enforce content filtering on prompts and responses according to policy rules, but Guardrails does not replace access control and does not filter raw source references returned in this flow.

### 5. What Should You Monitor in Production?

Beyond answer quality, keep a close watch on these operational areas:

* **IAM:** Grant each component only the least-privilege permissions required for its role.
* **Encryption & Logging:** Protect stored data with KMS and define what gets logged along with retention periods.
* **CloudWatch:** Monitor errors, latency, ingestion status, and application metrics.
* **CloudTrail:** Enable data events for Bedrock Knowledge Bases if you need an audit trail of `Retrieve` and `RetrieveAndGenerate` calls these data events are not logged by default.
* **Cost Tracking:** Measure costs across ingestion, vector storage, retrieval, and token generation, and set up **AWS Budgets** alerts early.

Before rolling out broadly, test clear-answer questions, multi-source synthesis questions, insufficient-context questions, and unauthorized document access attempts.

To start small, select a curated set of approved documents, build a business validation question set, verify both answers and citations, and then expand to additional departments.

Once the chatbot reliably answers questions from internal docs, the next step is enabling the agent to create leave requests, open tickets, or look up orders. Connecting enterprise tools via **MCP** is covered in the next article.

If you were deploying this in your company, would you start with HR policies, operational runbooks, or product documentation?

---

**References:**  
AWS Docs - Amazon Bedrock Knowledge Bases, `RetrieveAndGenerate`; AWS Security Reference Architecture - Data and retrieval.

`#AWS` `#AmazonBedrock` `#RAG` `#GenerativeAI` `#EnterpriseAI`
