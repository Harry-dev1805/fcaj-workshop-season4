---
title: "CI/CD Automation"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

Instead of deploying from developer laptops or storing long-lived `AWS_ACCESS_KEY_ID` credentials inside GitHub Secrets, **Student Flea Market** uses **GitHub Actions + AWS IAM OIDC** for the backend and **Vercel Git Integration** for the static-exported frontend.

---

### 1. Backend CI/CD: GitHub Actions + OIDC (`github-deploy.yaml`)

1. **Provision the OIDC Identity Provider & IAM Role:**
   - The `student-market-dev-github-deploy` CloudFormation stack creates an IAM OIDC trust policy scoped strictly to the authorized GitHub repository (`AWS-Final-Project-Season-4/student-flea-market-be`) and target branch (`main`), plus a deployment artifact bucket.
   - Because GitHub requests short-lived STS credentials per job via `AssumeRoleWithWebIdentity`, zero static AWS keys are stored in GitHub Secrets.

2. **Pipeline Execution Flow (Triggered on Push to `main`):**
   - **Test:** Runs automated backend unit/integration tests (`dotnet test` across `StudentFleaMarket.Tests`: `OriginVerifyMiddlewareTests`, `ImageProcessorTests`, `MediaUploadTests`, `AvatarUploadTests`).
   - **Build:** Runs `sam build` for the API stack.
   - **Deploy:** Authenticates via OIDC, runs `sam deploy` to update `student-market-dev` (`SkipDatabaseSeed=true`), and verifies `/health`.
   - **Fail-Safe:** If any test or build step fails, the workflow aborts cleanly before touching live AWS resources.

3. **Database Migration Discipline:**
   - Run EF Core migrations manually against Supabase using the Session Pooler *before* merging schema changes into `main` so Lambda cold starts never pay migration overhead.

> **Console Check:** Open **IAM → Identity providers** to verify `token.actions.githubusercontent.com` is registered, and inspect the GitHub OIDC Role's **Trust relationships** to confirm repository/branch scoping.

---

### 2. Frontend CI/CD: Next.js Static Export on Vercel

1. **Connect Repository:** Import `student-flea-market-fe` into **Vercel (Hobby plan — $0)** targeting the `main` branch.
2. **Environment Configuration:** Set `NEXT_PUBLIC_API_URL=<CloudFrontBaseUrl>/api` (and optional `NEXT_PUBLIC_GOOGLE_CLIENT_ID`) in Vercel Project Environment Variables.
3. **Automatic Build & Deploy:** Every push to `main` triggers `next build` (static export) and publishes over managed HTTPS.
4. **Synchronize Production CORS Origin:** Once Vercel assigns your HTTPS domain (e.g., `https://student-flea-market.vercel.app`), redeploy **both** `student-market-dev-media` and `student-market-dev` with `FrontendOrigins=<your-vercel-domain>` so browser API calls and S3 presigned POSTs succeed cleanly.

<!-- Placeholder: insert screenshots of GitHub Actions successful run, IAM OIDC Identity Provider/Trust Policy, and Vercel deployment dashboard from static/images/5-Workshop/5.7-Deployment-automation/ -->
