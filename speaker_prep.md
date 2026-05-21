# Speaker Prep — AWS UG Singapore Talk
## "Running AI Agents That Control Computers"

Two sections:
1. **[AWS Service Primer](#part-1-aws-service-primer)** — Services you're less familiar with, explained with enough depth to answer audience questions confidently
2. **[Speaker Script](#part-2-speaker-script)** — Slide-by-slide narrative, ~25 minutes

---

# Part 1: AWS Service Primer

You're solid on EC2, S3, DynamoDB, ECR, SageMaker. This covers the rest.

---

## ElastiCache for Redis

**What it is:** Managed Redis on AWS. You get a Redis endpoint, AWS handles patching, failover, backups. You don't SSH into it — you just connect from your app.

**What Redis actually is:** An in-memory key-value store. Everything lives in RAM, so reads/writes are sub-millisecond. It supports rich data structures beyond simple KV: lists, sets, sorted sets, pub/sub channels, streams. This is why it shows up in five different roles in the architecture — it's not a one-trick cache.

**Key Redis operations in this architecture:**

| Operation | What it does | Used for |
|---|---|---|
| `BLPOP` | Blocking pop — sleeps until a value appears in a list | Workers waiting for jobs / free containers |
| `PUBLISH` / `SUBSCRIBE` | Pub/sub messaging | Streaming agent events to the frontend in real time |
| `SET NX` | Set-if-not-exists — atomic lock | Preventing two users from running the same agent simultaneously |
| `WATCH / MULTI / EXEC` | Optimistic transaction — abort if watched key changed | Atomic container state transitions (prevents double-grab) |
| `HSET / HGET` | Hash map operations | Storing container metadata (id, state, job_count) |

**Why not just use PostgreSQL for all this?** Postgres can do locks and queues — but Redis atomic ops are ~10× faster and it doesn't need a connection pool for short operations. The pub/sub model also maps naturally onto what Celery already uses for task queuing.

**Gotcha for the audience:** ElastiCache Redis doesn't support persistence by default in the way a database does. It's designed for data you can reconstruct. In this architecture, Redis holds *coordination state*, not source-of-truth data — so that's fine.

---

## Aurora PostgreSQL

**What it is:** AWS-managed PostgreSQL with a custom storage engine. From your app's perspective it's just Postgres — same driver, same SQL. The difference is under the hood: storage is distributed across 6 copies in 3 AZs automatically, and reads/writes go to that storage layer rather than local disk.

**Key difference from RDS PostgreSQL:** RDS is essentially "EC2 with Postgres installed and managed for you." Aurora's storage layer is decoupled from compute — you can add read replicas in seconds because they share the same storage. Failover is faster (~30s vs minutes).

**Aurora Serverless v2:** Scales compute capacity in fractions of ACUs (Aurora Capacity Units) up and down automatically. Good for variable workloads but adds ~20–30ms when scaling from zero. In this architecture, Aurora holds job history, agent specs, task lifecycle, conversation logs — accessed at moderate frequency, not on the sub-10ms hot path.

**pgvector:** An extension (installed in Aurora) that lets you store and search embedding vectors with SQL. Useful for RAG — e.g., `SELECT * FROM docs ORDER BY embedding <-> $query_embedding LIMIT 5`. Slower than a dedicated vector DB but keeps everything in one place for offline/batch workloads.

---

## Application Load Balancer (ALB)

**What it is:** Layer 7 (HTTP/HTTPS) load balancer. Routes requests to your EC2 instances based on rules you define.

**Why it matters beyond "distributing load":**
- **Target Groups:** ALB routes to a target group, which is decoupled from the ASG. When ASG adds a new EC2, it registers in the target group automatically and ALB starts sending it traffic only after health checks pass.
- **Listener rules:** You can route `/api/*` to one target group and `/static/*` to another, or route based on headers.
- **Health checks:** ALB polls `/health` on each instance every N seconds. Unhealthy instances are drained (existing connections finish) then removed. This is what makes zero-downtime deployments possible.
- **HTTPS termination:** ALB handles TLS — your app receives plain HTTP. This is where the ACM certificate lives.

**Internal vs internet-facing:** In this architecture, the ALB is *internal* — only reachable from the VPN/intranet. That's a significant security decision: the attack surface is zero from the public internet.

---

## WAF (Web Application Firewall)

**What it is:** A rule engine that sits in front of ALB (or CloudFront) and inspects every HTTP request before it reaches your app.

**What it actually blocks:** AWS Managed Rule Groups cover the OWASP Top 10 — SQL injection in query params, XSS in request bodies, known malicious IPs, oversized requests, etc. You attach a WebACL (access control list) to your ALB and pick which rule groups to enable.

**What it doesn't do:** It's not a silver bullet. It operates at the request level and can't see inside encrypted payloads or catch application-level logic bugs. Think of it as the first line of defense, not the only one.

**Cost model:** ~$5/month for the WebACL + $1/million requests + per-rule costs. Not expensive for an internal tool.

---

## Secrets Manager

**What it is:** Encrypted secret storage with an API. You store a secret (DB password, API key), and your app calls `get_secret_value(SecretId='my-secret')` to fetch it at runtime. Supports automatic rotation via Lambda for supported services (RDS, etc.).

**The trap everyone falls into:** Using it on the hot path. Every `get_secret_value` call hits the AWS API — ~100ms latency and AWS rate-limits you at scale. The right pattern is **fetch once at container startup**, store in environment variables, never call it again during request handling.

**Why it exists (and when it's worth it):**
- Centralised audit trail — CloudTrail logs every secret access
- Rotation without redeployment — rotate a DB password and apps pick it up on next restart
- IAM-controlled access — only your EC2 instance role can read specific secrets

**In this architecture:** `entrypoint.sh` calls `aws secretsmanager get-secret-value` for each secret on startup, exports to env vars, then never touches Secrets Manager again. This is the correct pattern.

---

## STS (Security Token Service) + AssumeRole

**What it is:** STS issues *temporary* AWS credentials (access key + secret key + session token) that expire after a set time. `AssumeRole` is the API call that says "I want to temporarily act as this other IAM role."

**Why this matters for agent sandboxing:**
The agent containers must not have long-lived AWS credentials. If an agent is compromised, static credentials are a disaster. Instead:
1. The *host EC2 instance* has an IAM instance profile role
2. That role is allowed to call `STS:AssumeRole` to assume a more limited role
3. The host generates a presigned S3 URL using credentials from that limited role
4. The presigned URL is passed to the agent container
5. The agent uploads/downloads via the URL — **zero AWS credentials ever enter the container**

**Presigned URLs:** A presigned URL encodes the credentials and request signature inside the URL itself. It has an expiry. Anyone with the URL can perform that one specific S3 operation until it expires — no AWS SDK, no credentials needed.

**The 12-hour trick:** EC2 instance profile credentials expire every 6 hours max. But if you call `AssumeRole` with `DurationSeconds=43200`, the STS session lasts 12 hours. The presigned URL generated from those STS credentials also inherits that 12-hour validity. This matters because long agent jobs (up to 60 min) need the download URL to stay valid after the job finishes.

---

## CloudWatch (Custom Metrics + ASG Integration)

**What you probably know:** CloudWatch as a logging and dashboarding tool. The deeper part is custom metrics and how they connect to Auto Scaling.

**Custom metrics:** By default CloudWatch monitors EC2 (CPU, network, disk). You can publish *any number* you want as a custom metric. In this architecture, a background thread reads the Celery queue length from Redis every 30 seconds and publishes it:

```python
cloudwatch.put_metric_data(
    Namespace='AgentPlatform',
    MetricData=[{
        'MetricName': 'RedisQueueLength',
        'Value': queue_length,
        'Unit': 'Count'
    }]
)
```

**Alarms → ASG:** A CloudWatch Alarm watches `RedisQueueLength`. When it's above threshold for N consecutive periods, it triggers a *scaling policy* on the ASG. The ASG then launches a new EC2 instance. This is the full chain: Redis queue → custom metric → CloudWatch alarm → ASG scaling policy → new EC2 instance.

**Why not CPU?** AI agents are I/O-bound — they wait on LLM APIs and browser page loads. CPU stays low (5–15%) even with 50 jobs queued. CPU-based scaling would never trigger. Queue depth is the honest signal of user-facing demand.

---

## Auto Scaling Group (ASG)

**What it is:** A group of EC2 instances managed as a fleet. ASG maintains a desired count, replaces unhealthy instances, and scales in/out based on policies.

**Key concepts:**
- **Launch Template:** The blueprint for new instances — instance type, AMI, IAM role, security groups, user data script. When ASG needs to launch an instance, it uses this template.
- **Desired / Min / Max:** The fleet size constraints. ASG keeps instance count at desired, won't go below min, won't exceed max.
- **Scale-out policy:** When alarm triggers → increment desired count. New instance launches, registers with ALB target group, passes health check, starts receiving traffic.
- **Scale-in protection:** You can protect instances that are running jobs from being terminated during scale-in. Without this, ASG might kill an instance mid-agent-run.

**The baked AMI trick (slide 21):** Normal instance startup downloads dependencies at boot — slow and fragile. Instead: launch one "bake" instance, pre-install Docker + pull ECR images + download binaries, create an AMI snapshot of it, use that AMI in the Launch Template. New instances start from the pre-baked state in ~60s instead of 5–10 minutes.

---

## Lambda

**What it is:** Serverless function execution. You give AWS a function (Python/Node/etc.), and it runs it in response to a trigger — HTTP request, S3 event, EventBridge schedule, etc. You pay per invocation and per 100ms of execution. No servers to manage.

**Hard constraints relevant to this architecture:**
- 15-minute execution timeout — hard limit, not configurable
- No persistent local state between invocations
- No nested containers (can't run Podman inside Lambda)
- No `fork()` support
- `/tmp` limited to 10GB, ephemeral

**Where Lambda is exactly right:** Short, stateless, event-driven tasks. In this platform, Lambda handles **scheduled PII cleanup** — triggered by EventBridge on a cron, runs a few seconds, deletes expired data from Aurora and S3. Perfect fit.

**Cold starts:** Lambda has its own cold start problem — first invocation after inactivity spins up a new execution environment. For infrequent tasks (daily cleanup) this doesn't matter. For user-facing latency it does — which is part of why EC2 with a warm pool wins for the agent runner.

---

## GuardDuty

**What it is:** Threat detection service that continuously monitors your AWS account for malicious activity. It analyses CloudTrail logs, VPC Flow Logs, DNS logs, and — relevant here — S3 object uploads.

**Malware Protection for S3:** When enabled, GuardDuty scans objects uploaded to designated S3 buckets. After scanning, it adds a tag to the object:
- `GuardDutyMalwareScanStatus: NO_THREATS_FOUND`
- `GuardDutyMalwareScanStatus: THREATS_FOUND`

**How it's used here:** Agents browse the web and may download files from arbitrary sites. Those files go to `s3://bucket/incoming/`. The portal polls `GetObjectTagging` on the object — it won't serve a presigned download URL until the tag is `NO_THREATS_FOUND`. Files that fail stay in `incoming/` and never reach users.

**Why not scan client-side?** The agent is sandboxed and untrusted. You can't trust a virus scanner running inside the agent container. GuardDuty runs outside the sandbox entirely.

---

## ACM PCA (Private Certificate Authority)

**What it is:** AWS Certificate Manager Private CA. It lets you run your own internal CA to issue TLS certificates for internal services — ones that don't need to be trusted by the public internet.

**ACM vs ACM PCA:**
- **ACM (public):** Free, AWS manages the CA, certificates trusted by all browsers. For public-facing domains.
- **ACM PCA:** You pay ~$400/month for the CA, you control it, you issue certificates for internal hostnames that have no public DNS. For internal services.

**In this architecture:** Internal services communicate over HTTPS with certificates from the PCA. This is what IMDSv2 and HSTS enforcement builds on — all internal traffic is TLS, preventing credential interception on the internal network.

---

## IMDSv2 (Instance Metadata Service)

**What it is:** EC2 instances can query `http://169.254.169.254/latest/meta-data/` to get their own metadata — instance ID, IAM role credentials, tags, etc. This is how the instance knows its own identity without hardcoded values.

**Why v2 matters:** IMDSv1 required just a `GET` request — no authentication. Any process on the instance (including a compromised agent container if network isolation failed) could steal the EC2's IAM credentials by curling that URL. IMDSv2 requires a PUT request first to get a token, then use that token. It's not a perfect defense but it eliminates a whole class of SSRF attacks.

**In CloudFormation:** You enforce IMDSv2 in the Launch Template with `HttpTokens: required`. IMDSv1 requests are rejected.

---

## CloudFormation

**What it is:** Infrastructure as code. You write YAML/JSON templates describing AWS resources, and CloudFormation creates/updates/deletes them as a *stack*. Change the template, run `update-stack`, CloudFormation figures out the diff and applies it safely.

**Why it matters operationally:**
- **Reproducibility:** Spin up an identical environment for staging/prod from the same template
- **Drift detection:** CloudFormation can detect if someone manually changed a resource outside of IaC
- **Rollback:** If a stack update fails, CloudFormation can roll back to the previous state automatically
- **Dependencies:** You declare dependencies between resources (`DependsOn`, `!Ref`, `!GetAtt`) and CloudFormation resolves creation order

**What it manages in this architecture:** Almost everything — ASG, ALB, target groups, security groups, IAM roles, Lambda, EventBridge rules, CloudWatch alarms, ACM PCA certificates. The goal is that no human manually clicks through the AWS console to configure production infrastructure.

---

# Part 2: Speaker Script

Approximate timing per section:
- Opening + context: 3 min (slides 1–4)
- Architecture overview: 2 min (slide 5)
- Containerisation: 7 min (slides 6–9)
- Queue & storage: 6 min (slides 10–15)
- Compute: 4 min (slides 16–18)
- Security: 3 min (slides 19–21)
- Putting it together: 2 min (slide 22)
- Wrap: 1 min (slides 23–24)

---

## Slide 1 — Title

> "Hi everyone. So the title says 'AI agents that control computers' — and I want to start by being precise about what that actually means, because it's not the same as a chatbot, and the difference is what makes this architecturally interesting.
>
> Quick show of hands — who here has built something using the OpenAI or Claude APIs? *(pause)* Great. This talk is about what happens when you take that one step further — when the agent doesn't just *generate text*, it actually *uses a computer* to complete a task. It opens a browser, navigates to a website, clicks things, fills forms, reads what's on screen, and makes decisions. That's a fundamentally different problem to solve."

---

## Slide 2 — What is a Computer-Use Agent?

> "The old way — you call an LLM, you get text back, you display it. The LLM is stateless. It doesn't know what happened before unless you pass it context.
>
> The new way — the agent has tools. It can take a screenshot of the screen, it can click, it can type, it can run terminal commands. It operates in a loop: observe what's on screen, decide what to do next, act, repeat — until the task is done or it gives up. Claude's Computer Use API, OpenAI's computer-use models — these are the building blocks.
>
> The examples on the right — these aren't demos. These are production workloads we need to support: logging into a legacy procurement portal, extracting data from a PDF on a supplier's website, filling in a multi-page government form. Things that don't have APIs."

---

## Slide 3 — Sandboxing is Non-Negotiable

> "So here's the problem. If your agent can control a computer — browse, click, download, execute commands — and you run that on a shared server, you have a serious security issue.
>
> The failure modes aren't theoretical. An agent could navigate to a malicious site and download a payload. It could reach your internal network because the browser has no restrictions. If it runs as root and crashes the host, every other user's job dies too. Cookie and localStorage from one user's session could bleed into the next job if you don't clean up properly.
>
> This is the foundational constraint that every single architectural decision in this talk flows from. The agent is untrusted by design. You treat it like external user input — you don't give it credentials, you don't give it network access beyond what it needs, and you contain the blast radius when it does something unexpected."

---

## Slide 4 — The Use Case

> "The context for what I'm going to show you is a platform for running these kinds of agents in production. Multi-tenant — multiple users, multiple agent types, running concurrently. Each job gets its own isolated environment. Jobs can run for minutes or up to an hour.
>
> The stack: Python backend, Celery for task queuing, Redis for coordination, FastAPI, React frontend. Deployed on AWS. I'm going to walk through the AWS architectural decisions — why we picked each service, and more interestingly, the cases where the obvious choice turned out to be wrong."

---

## Slide 5 — Full Architecture (14 Services)

> "Here's the full picture. 14 AWS services. I'm going to be honest — when you first see this, it looks like a lot. But each service is here for a specific reason, and I'll show you how they connect.
>
> I've grouped the talk into four sections: containerisation — how we actually run and isolate agents; queue and storage — how jobs move through the system and where data lives; compute strategy — EC2 versus Lambda and how we scale; and security — how we make sure an agent can't escape its sandbox.
>
> Let me start at the bottom of the stack."

---

## Slide 6 — Section: Container-in-Container

> "Section one: containerisation. This is the most operationally novel part of the architecture, and it's where a lot of the complexity lives."

---

## Slide 7 — Three Layers of Isolation

> "Three layers. The outer layer is your EC2 host — a memory-optimised instance because we're running many browser processes simultaneously, and browsers are RAM-hungry.
>
> Inside that, a Docker container running the application — Celery workers, the FastAPI health server, all the AWS clients. This is the 'normal' part.
>
> Inside *that* — Podman. A pool of pre-launched agent containers, each one isolated from the others and from the host. Each agent gets a browser, a virtual display, Playwright, and hard resource caps. It runs as the `nobody` user — no privileges.
>
> Two questions always come up here. First: why Podman and not Docker-in-Docker? Docker-in-Docker requires the `--privileged` flag, which effectively gives the container root access to the host. Podman is daemonless and rootless — it doesn't need that. Second: why not Lambda or Fargate? Lambda has a 15-minute hard timeout and doesn't support nested containers. Fargate doesn't allow container-in-container without privileged mode. Neither fits."

---

## Slide 8 — Warm Container Pool

> "Cold start without a warm pool: 15 to 20 seconds. You're pulling the container image, initialising Playwright, launching Chrome — Chrome alone spawns 5+ processes. Users wait 15 seconds before anything happens. That's not acceptable.
>
> The solution is a warm pool. We keep a set of containers pre-launched and paused. When a job arrives, we unpause one — about 50 milliseconds. Then we fork a child process for the job. The fork trick is key: the parent process has already imported all Python modules, initialised the browser, loaded everything into memory. `fork()` creates a copy of that process using copy-on-write — modified memory pages get copied, but the 200MB+ of loaded modules are shared. The job starts in about 350ms total.
>
> 19 seconds to 500ms. That's not just an optimisation — it's the difference between a product people use and one they abandon."

---

## Slide 9 — Celery + Redis: How a Job Gets Executed

> "Now, how does a job actually move through the system?
>
> The state machine on the top shows the lifecycle of a container in the pool: available → acquired → executing → cleaning → available again. If something goes wrong, it goes to dirty state — and Celery Beat recovers it.
>
> The numbered flow on the left is what happens when you call `submit_job()`. It goes into Redis DB zero as a Celery task. A worker is sleeping on a BLPOP — that's a blocking pop, it wakes up the instant something appears in the queue, zero polling overhead. It grabs a free container from the pool, which is another BLPOP on DB six. The agent starts, and events stream back via Redis pub/sub on DB three — every click, every screenshot, every token — that's what powers the live UI.
>
> The right side is the part nobody thinks about until something breaks. Celery Beat is a scheduler running alongside the workers. Every two minutes it checks: is any container stuck in 'acquired' state for more than five minutes? That means a worker crashed mid-acquisition. It marks it dirty and recycles it. Every ten minutes: are there Podman containers running on the host that aren't tracked in Redis? Reclaim them. This watchdog is what prevents the pool from silently deadlocking."

---

## Slide 10 — Section: Queue Orchestration

> "Section two: queue and storage."

---

## Slide 11 — One Redis, Six Jobs

> "We're using a single ElastiCache Redis cluster but with six logical databases — you reference them by a suffix on the connection URL, `/0` through `/6`. This gives you logical isolation without separate connection pools or separate infrastructure.
>
> The reason this is worth calling out: each database serves a completely different access pattern. DB zero is a FIFO task queue. DB three is pub/sub for live streaming. DB five is rate limiting. DB six is the container pool state machine. These are very different shapes of data — but Redis handles all of them natively because of its rich data structure support.
>
> If you flushed DB five by accident, you'd lose rate limit counters — annoying but recoverable. If you flushed DB zero, you'd lose queued jobs. The database separation means you can operate on one without risk to the others."

---

## Slide 12 — Section: Database Decision

> "The storage section. Five AWS storage services in this architecture, each chosen for a specific reason. Let me give you the decision framework."

---

## Slide 13 — Database Decision Matrix

> "The columns that matter most are latency and use case.
>
> Redis under a millisecond — you use it for anything that needs real-time coordination. Task queue, container pool, live event streaming, rate limiting. Not for data you care about long-term.
>
> DynamoDB at around 5ms — key-value lookups at high throughput with predictable latency. Auth tokens, session data. The billing model scales to zero, so good for spiky traffic.
>
> Aurora PostgreSQL at 10ms — you reach for it when you need SQL. Joins, transactions, complex queries. Job history, agent specs, conversation logs. Also: pgvector extension for embedding search, which is relevant if you're doing RAG on top of agent outputs.
>
> S3 at 50–200ms — for anything large or infrequently accessed. Screenshots, recordings, model artifacts. Cheapest per-GB at scale by far.
>
> Secrets Manager at 100ms-plus — and here's the key point — you use it *only at startup*. Never on a hot path. We'll look at a case study where we learned this the hard way."

---

## Slide 14 — Secrets Manager → DynamoDB Migration

> "The case study: we were initially storing auth tokens in Secrets Manager. It made intuitive sense — tokens are secrets, Secrets Manager stores secrets.
>
> The problem: every API request needed to validate the auth token. That meant a Secrets Manager call on every request — 100ms per call, and AWS rate-limits you at scale. We also needed to do reverse lookups: given a token, which agent does it belong to? Secrets Manager has no query capability. You can't filter by value.
>
> We migrated to DynamoDB. 5ms lookups. GSI on the token hash for reverse lookups in constant time. On-demand billing — it scales to zero when there's no traffic. TTL attribute for automatic token expiry.
>
> The migration was done with a dual-write pattern: write to both systems simultaneously, read from Secrets Manager (source of truth), then flip reads to DynamoDB once we'd verified consistency, then stop writing to Secrets Manager. Zero downtime.
>
> The lesson: Secrets Manager is for secrets that are read at startup — database passwords, API keys for third-party services. It's not a general-purpose credential store."

---

## Slide 15 — Choosing Storage by Data Type

> "The framework summarised: hot path under 10ms goes to Redis or DynamoDB. Relational data that needs SQL goes to Aurora. Large binary files go to S3. Startup-only secrets go to Secrets Manager.
>
> The GenAI column on the right is worth a second: Redis for token streaming and tool call events — that's your sub-millisecond requirement when you're streaming responses live. S3 for embedding vectors at rest and training data. Aurora with pgvector for semantic search — it's slower than a dedicated vector database but avoids adding another service to the stack for offline workloads."

---

## Slide 16 — Section: Compute

> "Section three: compute. Specifically, Lambda versus EC2, and how you scale."

---

## Slide 17 — EC2 vs Lambda

> "Lambda is the obvious default for cloud-native workloads, and AWS pushes it hard. But for this use case, Lambda fails on multiple dimensions simultaneously.
>
> 15-minute hard timeout. Our agents run up to an hour. Hard no. No nested containers — we need Podman inside Docker inside EC2. Lambda doesn't support that. No fork() — which is the technique behind our 40× cold start improvement. No persistent local disk beyond a 10GB ephemeral tmp volume.
>
> EC2 with an ASG gives us everything Lambda doesn't: unlimited execution time, full container control, warm pool and fork support, fine-grained cgroup resource limits per agent.
>
> Where Lambda *is* right: our PII cleanup job. Triggered nightly by EventBridge, runs for a few seconds, deletes expired data. No state, no long duration, no container needs. Lambda is perfect for it. The lesson isn't 'always use EC2' — it's know which service fits which shape of workload."

---

## Slide 18 — Scaling on Queue Depth, Not CPU

> "Here's a trap that's easy to fall into. You set up ASG with the default CPU scaling policy. Your AI workload deploys. Load increases — 50 jobs are queued, users are waiting. CPU sits at 12%. ASG doesn't scale. Nobody is alerted. The queue just grows.
>
> Why? Agents spend 80–90% of their time waiting. Waiting for Claude to respond. Waiting for a page to load. Waiting for a form to submit. CPU-bound processes use CPU. I/O-bound processes wait. AI agents are almost entirely I/O-bound.
>
> The fix: publish queue depth as a custom CloudWatch metric. A background thread reads the Celery queue length from Redis every 30 seconds, calls `put_metric_data`. CloudWatch Alarm watches that metric. ASG scaling policy says: if queue depth is above 10 for two consecutive periods, launch a new instance.
>
> The full chain: Redis → custom metric → CloudWatch Alarm → ASG Scale-Out → new EC2 → more agent capacity. This is the honest signal of user-facing demand."

---

## Slide 19 — Section: Security

> "Section four: security. Given that the whole premise is 'untrusted agents running arbitrary browser sessions', let me walk through how each layer defends."

---

## Slide 20 — Security: Every Layer Counts

> "WAF plus ALB: every request is inspected against OWASP managed rule groups before it reaches the application. SQL injection, XSS, known malicious IPs. The ALB itself is internal-only — not reachable from the public internet at all.
>
> GuardDuty malware protection: any file an agent downloads goes to S3 `incoming/`. GuardDuty scans it automatically and tags the object. The portal polls that tag before it'll ever serve a download URL to a user. If the file is flagged, it never leaves `incoming/`. The agent can't be trusted to scan its own downloads — GuardDuty runs entirely outside the sandbox.
>
> STS and presigned URLs: agent containers have zero AWS credentials. They receive a presigned S3 URL from the host. They use that URL to upload or download. If the container is compromised, there are no credentials to steal — just a time-limited URL for one specific S3 operation.
>
> Secrets Manager with the startup-only pattern: all secrets fetched once in `entrypoint.sh`, exported to environment variables, never touched again during request handling.
>
> Network sandboxing: each Podman container gets its own network namespace. DNS filtering prevents agents from reaching internal services. Allowlist: only the LLM proxy and approved external APIs.
>
> CloudFormation enforces IMDSv2 — the instance metadata service requires a token before returning EC2 credentials. This closes a whole class of SSRF attacks where a compromised process curls the metadata endpoint to steal the instance role's credentials."

---

## Slide 21 — ECR + CloudFormation: Bake, Store, Launch

> "Two infrastructure topics worth calling out explicitly.
>
> ECR: both images — the outer Docker image and the inner Podman agent image — live in ECR. ECR does image scanning on push, so vulnerabilities are flagged before deployment, not after.
>
> The bake-and-launch pattern: cold instance startup is slow if you're pulling Docker images and installing dependencies at boot time. Instead: we launch one 'bake' instance, pre-install everything, create an AMI snapshot, and use that AMI in the Launch Template. New instances from ASG scale-out start from the pre-baked state. Seconds, not minutes.
>
> S3 as artifact store: binaries like the Docker buildx binary, SSL certificates, Lambda deployment ZIPs — these go to S3 and are pulled to EC2 at boot via cfn-init. This decouples the artifact lifecycle from the AMI — you update a binary in S3 without rebuilding the AMI.
>
> CloudFormation manages everything: ASG, ALB, IAM roles, Lambda, EventBridge rules, CloudWatch alarms. If you delete the stack, everything is gone. If you want a new environment, run the stack. That's the goal."

---

## Slide 22 — Digital Clone in Action

> "Let me tie everything together with a concrete example.
>
> Priya is a supply chain manager. She's been briefed once — her procurement playbook, her supplier contact list, her inventory rules. That context lives in the system. Now she submits a task: find 2,000 hydraulic seal units, cheapest across APAC suppliers, by Friday.
>
> The request hits ALB and WAF. Token validated against DynamoDB in 5ms. Job record created in Aurora. Celery task pushed to Redis. SSE stream opened — Priya can watch this happen live.
>
> A worker BLPOP-wakes, unpause a warm container in 50ms. The agent queries the internal ERP: 340 units in stock, shortfall 1,660. Writes that snapshot to Aurora.
>
> Now it opens five supplier portals — Singapore, Malaysia, Thailand, India, Japan. Logs in to each. Navigates to the part catalogue. Extracts price and lead time. Each call takes 6–9 minutes. The conversation transcripts are streaming back the whole time via Redis pub/sub to the frontend.
>
> After ranking by price and lead time, it picks PT Logistics in Indonesia — $2.18 per unit, 3-day lead. Fills the order form, uploads the PO PDF to S3 incoming. GuardDuty scans it, clears it. Presigned URL returned to Priya.
>
> Full conversation log, price comparison table, decision rationale — all in Aurora. Job ran 47 minutes. That is exactly why Lambda was never an option."

---

## Slide 23 — 5 Key Takeaways

> "Five things I want you to walk away with.
>
> One: sandboxing first. Every architectural decision follows from 'the agent is untrusted'. That's not a security afterthought — it's the design foundation.
>
> Two: Lambda has hard limits. Know what they are before you default to it. 15-minute timeout, no nested containers, no fork. For long-running stateful workloads — EC2.
>
> Three: right database for the right job. Redis for coordination and real-time. DynamoDB for hot-path KV. Aurora for relational state. S3 for large files. Secrets Manager only at startup. The cost model follows naturally from the access pattern.
>
> Four: scale on what actually drives demand. AI agents are I/O-bound. CPU-based scaling won't trigger when you need it. Publish queue depth as a custom metric, drive ASG from that.
>
> Five: the warm pool and fork trick. Pre-warm your containers with heavy dependencies loaded. Fork per job, copy-on-write. 19 seconds to 500 milliseconds. For a user-facing product, this isn't an optimisation — it's a requirement."

---

## Slide 24 — Thank You

> "That's the talk. Happy to go deeper on any piece — the state machine, the database migration, the GuardDuty integration, the CloudFormation specifics, any of it.
>
> One thing I'd genuinely like to hear from the room: how are you all handling the cold-start problem? Whether it's Lambda cold starts, container init times — curious what patterns people are using. Let's dig in."

---

## Likely Audience Questions + Suggested Answers

**"How do you handle an agent that goes into an infinite loop?"**
> Two mechanisms: hard resource caps at the container level (CPU throttle kicks in, doesn't kill other containers) and Celery Beat's 61-minute executing timeout — any container in executing state beyond that gets marked dirty and recycled. The 61-minute threshold is intentional: it's just above the maximum legitimate job duration.

**"Why not use Kubernetes instead of your own container pool?"**
> K8s pod startup overhead for this workload is too high — a pod with a browser is 8–12 seconds even in a warm cluster. The warm pool with fork() gets to 500ms because we're not starting a new container, we're unpausing and forking an already-running process. You can't do that with K8s pods. We'd also need the `--privileged` flag or user namespaces for Podman-in-K8s, which adds complexity.

**"Isn't running a browser inside a container a huge resource footprint?"**
> Yes — each browser is roughly 300–500MB RAM. That's why you need a memory-optimised instance type and why you set hard memory limits per container. The resource caps also prevent one runaway agent from crowding out others on the same host.

**"How do you handle LLM API rate limits across concurrent agents?"**
> Rate limiting at the per-agent and per-user level in Redis DB five. The agent container goes through a proxy that enforces token budgets. If a job exceeds its token budget, it's flagged rather than silently overrunning.

**"What's the cost of running this vs a managed service?"**
> Managed agent platforms (like AWS Bedrock Agents or commercial options) don't give you the isolation model we need. The cost question is really: is the engineering complexity worth the control? For a multi-tenant production workload with security requirements — yes. For a prototype — probably not.
