<p align="center">
  <img src="./terminal.svg" width="100%" alt="A Linux terminal boots and runs neofetch: Amudin Numeri, AI and Full-Stack Engineer. Builds LLM pipelines, MCP servers and agent evals. Ships web, Android and AWS serverless apps. Open to remote roles.">
</p>


### `~/about`

I'm an AI and full-stack engineer who takes products from idea to production. I co-built and shipped a company website and Android app end to end, and today I focus on AI systems that hold up outside a demo: LLM pipelines with retries and structured output, MCP tooling that agents can use safely, and evals that prove it works.

### `~/projects --featured`

| Project | What it does | Stack |
|---|---|---|
| [**serverless-llm-pipeline**](https://github.com/Amudin/serverless-llm-pipeline) <sub>🚧 in progress</sub> | Document pipeline on AWS. A FastAPI endpoint starts a Step Functions workflow that chunks text, summarizes chunks in parallel with an LLM, merges them and extracts structured JSON, with retries, failure handling and a review path for low-confidence results. | Python · FastAPI · Lambda · Step Functions · DynamoDB · SAM · Bedrock |
| [**mcp-postgres-evals**](https://github.com/Amudin/mcp-postgres-evals) <sub>🚧 in progress</sub> | Read-only Postgres server for the Model Context Protocol plus an eval harness that scores an AI agent's answers against ground-truth SQL, and checks that it never writes data and ignores instructions planted in the database. | TypeScript · MCP · PostgreSQL (PGlite) · Vitest |
| [**Gesture & Voice Virtual Mouse**](https://github.com/Amudin/Gesture-and-voice-controlled-vertual-mouse) | Hands-free computer control: move and click the cursor with hand gestures and voice commands. | Python |
| [**Hostel-management-app**](https://github.com/Amudin/Hostel-management-app) | Booking system with room reservations, payments, a contact inbox and an admin panel. | PHP · MySQL · JavaScript |

### `~/stack`

```bash
amudin@github:~$ ls ~/stack
ai/        claude  bedrock  mcp  evals  prompt-engineering
frontend/  react  next.js  vite  tailwind
backend/   python  fastapi  typescript  node  express  php
realtime/  socket.io  redis  bullmq
cloud/     aws-lambda  step-functions  dynamodb  api-gateway  sam
data/      postgresql  prisma  dynamodb  mysql
mobile/    android  capacitor
tooling/   git  docker  github-actions  linux  pytest  vitest  playwright
```

### `~/shell`

<details>
<summary><code>amudin@github:~$ cat experience.log</code></summary>

```log
[2022-present]  Kradion Technologies PLC: Founder & Lead Backend Engineer
  ├─ Machinery rental marketplace: React, Node/Express, PostgreSQL + Prisma
  ├─ Payments: signed webhooks, idempotency, reconciliation, PDF receipts
  ├─ Auth: AWS Cognito, JWT refresh flows, role & organization-scoped access
  ├─ Realtime + jobs: Socket.IO, Redis, BullMQ with retries and recovery
  ├─ Android: Capacitor app with push, deep links, biometrics, offline SQLite
  └─ Delivery: Docker, Nginx, GitHub Actions, Sentry, Prometheus
[selected]      SystemONE: compliance platform, six-state transaction engine
[selected]      Asset management / CMMS: append-only event model + semantic search
[education]     BSc Computer Science, Addis Ababa University
```

</details>

<details>
<summary><code>amudin@github:~$ sudo hire amudin</code></summary>

```console
[sudo] password for recruiter: ••••••••
Checking skills ............. ok
Checking shipped products ... ok
Checking tests & CI ......... ok
Checking time zone .......... UTC+3, overlaps Europe and US Eastern mornings
Access granted. Amudin is open to remote roles.
```

</details>

### `~/principles`

```text
[ ok ]  Ship it, then make it better
[ ok ]  Tests and CI before "done"
[ ok ]  Fail loudly, retry safely, log everything
[ ok ]  Measure AI with evals, not vibes
```

```bash
amudin@github:~$ echo "Let's build something that ships."
```
