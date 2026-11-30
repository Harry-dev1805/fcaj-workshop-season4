---
title: "Optional Realtime Compute (ECS Fargate)"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

**Student Flea Market** supports two chat modes using the exact same ASP.NET Core 8 codebase:
1. **Default (Serverless):** REST polling/messaging handled on AWS Lambda with zero idle cost.
2. **Optional Realtime (Demo Mode):** WebSocket push via **SignalR** (`/hubs/chat`) hosted on **Amazon ECS Fargate (ARM64)** behind an **Application Load Balancer (ALB)** routed under CloudFront `/hubs/*`.

> **Cost Warning:** Running the `realtime` stack costs approx. **$1.26/day** ($38.40/month if left on 24/7: ALB + 1 ARM64 Fargate task + 3 Public IPv4 addresses). Deploy it **only during live demos or grading**, and run `teardown.ps1 -Only realtime` immediately afterwards (setting `DesiredCount=0` alone still incurs ALB and IPv4 charges of approx. $0.96/day).

---

### 1. Container Architecture (`Dockerfile` & `ChatHub.cs`)

Inspect the backend `Dockerfile` in `student-flea-market-be`:
- Uses a multi-stage `.NET 8` SDK build (`--platform=$BUILDPLATFORM`) cross-publishing `linux/arm64` binaries without requiring QEMU emulation.
- Exposes port `8080` (`ASPNETCORE_HTTP_PORTS=8080`) and runs under the non-root `USER app` account.
- Serves SignalR `ChatHub` at `/hubs/chat?access_token=<jwt>` (query-string JWT extraction via `JwtBearerEvents.OnMessageReceived` because browser WebSocket handshakes cannot attach custom `Authorization` headers), enforcing account ban status inside `OnConnectedAsync` and pushing real-time order-status cards directly inside 1-on-1 chats.

---

### 2. Provision Image Registry (`build.yaml`) & Container Build

The optional `student-market-dev-build` stack provisions **Amazon ECR** and an **ARM64 AWS CodeBuild** project so container images can be compiled cleanly on AWS (or pushed locally via Docker `buildx`):

```powershell
# Local ARM64 container build test (optional)
cd student-flea-market-be
docker buildx build --platform linux/arm64 -t student-market-api .
```

When using the project's deployment script, keeping `student-market-dev-build` provisioned costs virtually **$0** while letting you rebuild/re-enable realtime quickly before demos.

---

### 3. Toggle the Realtime Stack (`realtime.yaml`) for Demos

1. **Spin up (`approx. 8–10 minutes`)** using the repository script (deploys 1 ALB + 1 ECS Fargate ARM64 task `0.25 vCPU / 0.5 GB` reading SSM `/student-market/dev/api`, wired into CloudFront `/hubs/*` with `X-Origin-Verify`):

```powershell
.\Production\deploy.ps1 -Only realtime
```

2. **Verify in AWS Management Console:**
   - Open **ECS → Clusters → Services** and confirm 1 running ARM64 task (`HEALTHY`).
   - Open **EC2 → Load Balancers / Target Groups** and confirm the ALB routes port `8080` to the registered Fargate IP and rejects direct traffic bypassing CloudFront.
   - Open **CloudFront → Behaviors** and verify `/hubs/*` points to the ALB origin.

3. **Tear down immediately after the demo:**

```powershell
.\Production\teardown.ps1 -Only realtime
```

When torn down, `student-flea-market-fe` automatically detects WebSocket unavailability and falls back seamlessly to REST chat.

<!-- Placeholder: insert screenshots of ECS Fargate Service (Running task), ALB Target Group Healthy, and CloudFront /hubs/* behavior from static/images/5-Workshop/5.6-Realtime-compute/ -->
