---
title: "Blog 2 - MCP Tools for Enterprise AI Agents on AWS"
date: 2026-11-22
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Connecting MCP Tools for Enterprise AI Agents on AWS: Which Pattern Fits Best?

> *"Letting AI look up remaining leave days is fine. But if AI is going to submit leave requests, open tickets, or issue refunds, how do we keep control?"*

In the previous post, I shared a RAG chatbot architecture for internal document Q&A. Once you move into business actions, the agent needs tools to integrate with existing enterprise systems.

**MCP**, short for **Model Context Protocol**, provides a standardized protocol for agents to discover and invoke those tools.

Taking this into production inside an enterprise raises several practical questions: How do legacy APIs connect? Who is allowed to call which tool? Where are credentials stored? If something goes wrong, can every action be audited?

In the architecture shown below, I split the design into two layers: a tool gateway layer via **Amazon Bedrock AgentCore Gateway**, and an agent layer running models on **Amazon Bedrock**.

### Architecture Diagram

![MCP Tool Architecture for Enterprise AI Agents on AWS](/images/3-BlogsPosted/mcp-doanh-nghiep-v2.png)

<!-- Placeholder: add post screenshot image when uploaded -->

### 1. The Tool Layer: What Does AgentCore Gateway Do?

AgentCore Gateway provides a unified entry point for the tools an agent is permitted to call. Depending on your existing stack, you can expose **AWS Lambda** functions, REST APIs via **OpenAPI**, or **MCP servers**, without rebuilding existing business backends.

For example, if the company already runs a leave-balance API, you keep the current HR system intact and add a gateway target so the agent invokes the right operation cleanly.

There are two authentication directions to distinguish:

* **Inbound:** Authenticates the caller invoking the Gateway such as an end-user JWT or the calling application's IAM identity.
* **Outbound:** Authenticates the Gateway when calling downstream targets using an IAM role or credentials managed through **AgentCore Identity**, depending on target type.

Organizing credentials this way keeps secrets centralized and avoids embedding API keys inside source code or prompts.

The Gateway can also pair with interceptors to inspect/transform requests and responses, plus **AgentCore Policy** to evaluate Cedar authorization rules before any tool executes.

### 2. The Agent Layer: Three Connection Patterns in the Diagram

#### Option A — Reuse Existing Bedrock Agents
If an enterprise has already built agents with **Amazon Bedrock Agents**, you can use the `RETURN_CONTROL` mechanism so your application bridges calls to MCP.

When the agent decides to invoke an action, the application receives the action name and parameters, calls the MCP tool through the Gateway, and returns the execution result to the agent.

This fits teams wanting to leverage existing agent configurations. In exchange, the application must manage the MCP client, tool mapping, and the action-return loop itself.

#### Option B - Server-Side Tool Calls via the Responses API
With supported models and configurations, you declare the Gateway directly in the tool list. Amazon Bedrock handles discovering tools, invoking them server-side, and feeding results back to the model reducing orchestration boilerplate in your application code.

In the IAM-based integration illustrated here, the Gateway sees the application's identity rather than each individual employee's identity.

Setting `require_approval` to `"never"` also skips human confirmation between tool calls in that flow. Because of that, I prefer keeping this pattern limited to read-only or low-risk tools and scoping the exposed toolset strictly per use case.

#### Option C - Build a Custom Agent on AgentCore Runtime
You build the agent using **Strands Agents**, **LangGraph**, or another suitable framework with Bedrock models and deploy it onto **AgentCore Runtime**.

Here, the agent acts as an MCP client. With the right auth flow, it can forward the end-user token so the Gateway evaluates permissions against individual user identity.

This pattern fits multi-step workflows that require session control, fine-grained error handling, or explicit human-approval steps, though the engineering team owns building and maintaining that orchestration logic.

#### Quick Selection Guide
* **Already running Bedrock Agents:** Consider **Option A**.
* **Simple assistant, low-risk tools, minimal orchestration code:** Consider **Option B**.
* **Strict per-user identity control and multi-step business workflows:** Consider **Option C**.

All three patterns can reuse the shared Gateway tool layer. Whenever you switch how the agent layer is built, re-verify inbound/outbound authentication and authorization boundaries.

### 3. Walkthrough Example: Employee Requests a Leave Application

With **Option C**, a request typically flows as follows:

1. An employee signs into the application and submits a request.
2. The app invokes the agent, passing user credentials along the configured auth flow.
3. The model selects the leave-creation tool; the agent sends the tool call to AgentCore Gateway.
4. The Gateway authenticates the caller and evaluates authorization rules.
5. If permitted, the Gateway calls the HR system and returns the outcome to the agent.
6. The application reports the result back to the employee while logs and traces are recorded for monitoring.

Creating a request and approving a request should remain distinct operations in your tool design. An agent should never gain elevated privileges merely because a user phrased a prompt persuasively in natural language.

### 4. Controlling Actions with Policy

Suppose company policy allows automatic refunds under 1,000 USD. **AgentCore Policy** can evaluate the amount condition before allowing the refund tool to execute.

Requests exceeding that limit must be routed into an application-designed approval workflow being blocked by policy does not automatically create an approval flow on its own.

Likewise, a tool that reads payroll reports must be restricted to the proper user groups. Group-based rules over JWT claims require forwarding the user's identity to the Gateway and mapping claims consistently.

When `ENFORCE` mode is enabled, a request must match an applicable `permit` rule, while `forbid` rules take precedence on conflict. You can start with `LOG_ONLY` mode to inspect evaluation decisions without blocking traffic, verify both allowed and denied test cases, and then switch to enforcement.

Guardrails help moderate prompt and response content; policy rules and downstream business systems must still validate caller permissions and tool parameters.

### 5. Where Would I Start First?

I would start with a read-only tool group: checking remaining leave days, viewing order status, or reading support tickets. From there, validate user identity propagation, access control, audit logs, and error handling with a single pilot department.

When introducing write permissions, scope every tool tightly. Creating a ticket, deleting data, and issuing a refund carry very different blast radii and require controls proportional to the action.

Key decisions to lock down before scaling out:

* Which tools are exposed to each user group or application.
* Where credentials are stored and how tightly their permissions are scoped.
* How tool parameters are validated at both the tool boundary and the business backend.
* Which actions require human approval and where that approval step lives.
* Which sensitive fields might surface in tool outputs or logs.
* Who monitors failures, denied calls, and anomalous tool-invocation patterns.

MCP standardizes how agents connect to tools. To run enterprise AI agents safely, identity, authorization, and workflow controls still have to be engineered alongside the protocol itself.

If you were enabling one first task for an enterprise AI agent at work, would you start with information lookup, ticket creation, or a transactional workflow step?

---

**References:**  
AWS Docs - Amazon Bedrock AgentCore Gateway, Identity, Policy; Amazon Bedrock - Return of control and Server-side tool use.

`#AWS` `#AmazonBedrock` `#AgentCore` `#MCP` `#AIAgent` `#EnterpriseAI`
