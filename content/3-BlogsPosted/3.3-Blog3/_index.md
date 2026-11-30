---
title: "Blog 3 - RAG Chatbot on AWS with Terraform"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Building a RAG Chatbot on AWS with Terraform: From Architecture Diagram to Repeatable Infrastructure

> *"Dev is up and running. Now what do we have to reconfigure to spin up prod?"*

In the earlier post, I presented a RAG chatbot architecture combining S3, Amazon Bedrock Knowledge Bases, Lambda, API Gateway, Cognito, plus supporting security and observability services.

Once multiple cloud services depend on each other, manual console configuration quickly becomes hard to track: one environment has an IAM permission that another is missing, or someone tweaks a rule directly in the console and forgets to document it.

In this article, I translate that architecture into **Terraform**, paired with **GitHub Actions** so infrastructure changes are validated and reviewed before deployment.

### Architecture Diagram

![RAG Chatbot Infrastructure with Terraform and GitHub Actions](/images/3-BlogsPosted/terraform-rag.png)

<!-- Placeholder: add post screenshot image when uploaded -->

### 1. What Does Terraform Solve Here?

Terraform is an Infrastructure as Code (IaC) tool that lets you declare infrastructure as configuration code: which resources exist, their attributes, and how they connect.

For the RAG chatbot, that configuration spans the document bucket, vector index, Knowledge Base, Lambda functions, API endpoints, and the associated IAM permissions.

When a new environment is needed, the team reuses the shared configuration and supplies environment-specific variable values. Before changing live infrastructure, `terraform plan` previews exactly which resources will be created, updated, or replaced so reviewers can inspect the diff beforehand.

Because configurations live in Git, the team gains full change history, pull-request approvals, and traceable release versions.

### 2. Splitting the Architecture into Six Modules

In the diagram, I organize the infrastructure by responsibility:

* **`storage`:** S3 document bucket, S3 Vectors bucket/index, and KMS encryption key configuration.
* **`knowledge-base`:** Bedrock Knowledge Base, data source definition, and the IAM role used for retrieval.
* **`ingestion`:** EventBridge rule and Lambda function that triggers document synchronization.
* **`chat-api`:** API Gateway, chat handler Lambda, Cognito User Pool, and DynamoDB table.
* **`edge`:** CloudFront distribution and AWS WAF Web ACL.
* **`observability`:** CloudWatch logs/alarms, CloudTrail, and AWS Budgets alerts.

Modules exchange values strictly through inputs and outputs. For instance, `storage` outputs the vector index ARN consumed by `knowledge-base`. Terraform uses those explicit references to build the resource dependency graph automatically.

This structure clarifies where edits belong and narrows review scope. Still, some changes cut across multiple modules—for example, changing the embedding model configuration can require recreating the vector index.

Dev and prod share the same module code while keeping separate configurations and separate Terraform state. Beyond resource naming, the two environments can differ in storage sizing, log retention, deletion protection policies, and deployment permissions.

### 3. State: What Needs to Be Prepared First

Terraform relies on state to track the real-world resources managed by your configuration. When a team collaborates, store state centrally and enable locking so concurrent runs cannot overwrite each other.

In this architecture, state is stored in Amazon S3 with versioning, encryption, and restricted access enabled, using the S3 backend's `use_lockfile` locking option.

The state bucket and IAM permissions needed for the backend must exist before the application stack references them. Keep this setup in a separate `bootstrap` folder with its own isolated state rather than mixing it into frequently modified chatbot infrastructure.

Terraform state may contain sensitive values never commit state files to Git or share them like ordinary config files.

### 4. GitHub Actions Deployment Workflow

The proposed pipeline in the diagram works as follows:

1. A developer updates Terraform configuration and opens a Pull Request.
2. GitHub Actions checks formatting (`fmt`), validates configuration (`validate`), and generates a `plan`.
3. Reviewers inspect the planned diff-paying close attention to any resource deletions or replacements.
4. Once merged into `main`, the pipeline applies changes to `dev` automatically.
5. Before promoting to `prod`, the pipeline waits for manual approval configured on the `prod` GitHub Environment.

To authenticate with AWS, GitHub Actions uses **OIDC** to obtain short-lived credentials instead of storing long-lived IAM access keys in repository secrets.

The IAM role's trust policy should restrict access strictly to the authorized repository, branch, or environment, ensuring AWS access is granted only to trusted workflows and code sources.

Separate permissions for `plan` vs `apply`: the `plan` role gets read-only infrastructure access plus the required backend permissions (including lock-file operations when locking is enabled), whereas the `apply` role holds write permissions scoped to managed resources.

Ensure `plan` and `apply` always run against the exact same code revision and target environment. If a plan is regenerated right before `apply`, enforce review safeguards on any new diff.

### 5. RAG Infrastructure Gotchas That Are Easy to Miss

* Creating a Knowledge Base alone does not populate the chatbot-source documents still have to be uploaded and the ingestion job must finish cleanly.
* When multiple files change together, batch/debounce events, deduplicate triggers, and track follow-up runs. If an ingestion job is already in progress, do not silently drop incoming events assuming everything was synced.
* Vector index dimensions must match the chosen embedding model's output size. Manage that value consistently and inspect the Terraform plan closely, because replacing an index often requires re-ingesting documents.
* For AWS WAF protecting CloudFront, the Web ACL and related WAF resources must be created in `us-east-1`. Terraform handles this cleanly via a provider alias even when the rest of the chatbot runs in another Region.
* Protect long-lived source documents and critical data with proper backup, versioning, and retention policies. `prevent_destroy` helps block accidental deletion via Terraform while declared, but does not replace real backup controls.
* Pin tested Terraform and provider versions, commit the dependency lock file, and verify service availability in your target AWS Region before deploying.

### 6. What If Someone Edits Settings Directly in the Console?

During inspection and planning, Terraform detects out-of-band modifications on resources and attributes it manages commonly known as **drift**.

The team then decides whether to adopt the console change into Terraform code or revert infrastructure back to the declared state. Ignoring drift risks having the next `apply` overwrite an emergency console change.

Alongside Pull Request pipelines, schedule periodic drift checks and agree on a clear team workflow for recording urgent console hotfixes.

### 7. Where to Begin?

Start in `dev`: set up the remote backend, bring up a small slice of the infrastructure, read the `plan`, verify live behavior, and then expand to the remaining modules.

Next, spin up a second environment from the same modules to test state isolation and pipeline permission boundaries—this quickly exposes any assumptions hardcoded to the first environment.

Terraform makes infrastructure repeatable. Keeping the chatbot reliable in production still requires coordinating application code, source documents, ingestion workflows, and operational monitoring together.

When all of those pieces fit cleanly, the team can stand up new environments, review changes, and hand over operations with confidence.

If you have used Terraform on a real project, which part did you find hardest to manage: splitting modules, managing state, or scoping pipeline permissions?

---

**References:**
* HashiCorp - S3 backend: <https://developer.hashicorp.com/terraform/language/backend/s3>
* GitHub Docs - Configuring OpenID Connect in Amazon Web Services: <https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws>
* AWS Docs - Syncing a Knowledge Base data source: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-direct-ingestion.html>
* AWS Docs - AWS WAF for Amazon CloudFront: <https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works-resources.html>

`#AWS` `#Terraform` `#IaC` `#AmazonBedrock` `#RAG` `#GitHubActions` `#DevOps`
