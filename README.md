# Running AI Agents That Control Computers

**AWS User Group Singapore** — Talk slides & speaker notes

---

## What's in this repo

| File | Description |
|---|---|
| `presentation.html` | Full Reveal.js slide deck (23 slides, self-contained single file) |
| `speaker_prep.md` | AWS service primer + slide-by-slide speaker script (~25 min talk) |

---

## Talk Overview

Most AI agent demos are sandboxed in notebooks. This talk covers what it actually takes to run **computer-use agents in production** — agents that control a browser, write files, and execute multi-step workflows on behalf of real users.

We walk through a real enterprise deployment on AWS: how we built it, what we learned, and the specific architectural decisions that keep it safe, fast, and cost-effective.

### Key themes

- **Container-in-Container isolation** — Podman inside Docker inside EC2, and why each layer exists
- **Warm pool management** — cutting cold start from 19s to 500ms with a pre-warmed container pool
- **Queue orchestration with Celery + Redis** — how an agent job moves from API call to execution
- **Database decision-making** — why we use four different storage layers (Aurora, Redis, DynamoDB, S3)
- **Scaling on queue depth, not CPU** — SQS-driven ASG policies for bursty AI workloads
- **Security at every layer** — WAF, GuardDuty malware scanning, STS presigned URLs, network sandboxing

### AWS services covered

ElastiCache · Aurora PostgreSQL · ALB · WAF · Secrets Manager · STS · CloudWatch · ASG · Lambda · GuardDuty · ACM PCA · ECR · CloudFormation · DynamoDB

---

## Viewing the slides

Open `presentation.html` directly in a browser — no build step, no server needed. It loads Reveal.js 5.1.0 from CDN.

**Navigation:** Arrow keys or swipe. Press `S` for speaker notes. Press `F` for fullscreen. Press `?` for all shortcuts.

Or view the live hosted version on GitHub Pages: **https://sss2107.github.io/aws-ug-singapore-talk**

---

## About the speaker

**Sahil Sharma** — Senior Data Scientist, Singapore Airlines

Building AI agent platforms that do useful work in the real world, not just in demos.

---

## License

Slides and content are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — use freely with attribution.
