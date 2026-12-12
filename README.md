<p align="center">
  <img src="./terminal.svg" width="100%" alt="amudin@github:~$ whoami. Amudin Numeri, AI and Full-Stack Engineer. Open to remote roles.">
</p>

```text
         .--.            amudin@github
        |o_o |           ─────────────────────────────────────────────
        |:_/ |           Name      Amudin Numeri
       //   \ \          Role      AI & Full-Stack Engineer
      (|     | )         Builds    LLM pipelines, MCP servers, agent evals
     /'\_   _/`\         Ships     Web apps · Android apps · AWS serverless
     \___)=(___/         Langs     Python · TypeScript · JavaScript · PHP
                         Cloud     AWS Lambda · Step Functions · DynamoDB
                         Data      PostgreSQL · DynamoDB · MySQL
                         AI        Anthropic Claude · Amazon Bedrock · MCP
                         Shipped   Co-built a company website + Android app
                         Status    ● Open to remote roles
```

### `~/about`

I'm an AI and full-stack engineer who takes products from idea to production. I co-built and shipped a company website and Android app end to end, and today I focus on AI systems that hold up outside a demo: LLM pipelines with retries and structured output, MCP tooling that agents can use safely, and evals that prove it works.

### `~/projects --featured`

| Project | What it does | Stack |
|---|---|---|
| [**serverless-llm-pipeline**](https://github.com/Amudin/serverless-llm-pipeline) | Document pipeline on AWS. A FastAPI endpoint starts a Step Functions workflow that chunks text, summarizes chunks in parallel with an LLM, merges them and extracts structured JSON, with retries, failure handling and a review path for low-confidence results. | Python · FastAPI · Lambda · Step Functions · DynamoDB · SAM · Bedrock |
| [**mcp-postgres-evals**](https://github.com/Amudin/mcp-postgres-evals) | Read-only Postgres server for the Model Context Protocol plus an eval harness that scores an AI agent's answers against ground-truth SQL, and checks that it never writes data and ignores instructions planted in the database. | TypeScript · MCP · PostgreSQL (PGlite) · Vitest |
| [**Gesture-and-voice-controlled-vertual-mouse**](https://github.com/Amudin/Gesture-and-voice-controlled-vertual-mouse) | Hands-free computer control: move and click the cursor with hand gestures and voice commands. | Python |
| [**Hostel-management-app**](https://github.com/Amudin/Hostel-management-app) | Booking system with room reservations, payments, a contact inbox and an admin panel. | PHP · MySQL · JavaScript |

### `~/stack`

```bash
amudin@github:~$ ls ~/stack
ai/        claude  bedrock  mcp  evals  prompt-engineering
backend/   python  fastapi  typescript  node  php
cloud/     aws-lambda  step-functions  dynamodb  api-gateway  sam
data/      postgresql  dynamodb  mysql
mobile/    android
tooling/   git  github-actions  linux  pytest  vitest
```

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
