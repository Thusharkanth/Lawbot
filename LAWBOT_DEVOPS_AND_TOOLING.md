# LawBot Sri Lanka - Industry-Standard DevOps & Tooling Guide
### Making Your Project Production-Grade and Professional
**Date:** March 2026 | **Companion to:** LAWBOT_R&D_REPORT.md

---

## Table of Contents

1. [Containerization](#1-containerization)
2. [Version Control & Collaboration](#2-version-control--collaboration)
3. [CI/CD (Continuous Integration / Continuous Deployment)](#3-cicd-continuous-integration--continuous-deployment)
4. [Logging & Observability](#4-logging--observability)
5. [API Documentation](#5-api-documentation)
6. [Environment & Secret Management](#6-environment--secret-management)
7. [Testing Frameworks](#7-testing-frameworks)
8. [Code Quality & Linting](#8-code-quality--linting)
9. [Reverse Proxy & Web Server](#9-reverse-proxy--web-server)
10. [Process Management](#10-process-management)
11. [Database Migration Tools](#11-database-migration-tools)
12. [Monitoring & Alerting](#12-monitoring--alerting)
13. [Error Tracking](#13-error-tracking)
14. [Task Queues & Background Jobs](#14-task-queues--background-jobs)
15. [Infrastructure as Code](#15-infrastructure-as-code)
16. [Security Scanning](#16-security-scanning)
17. [Recommended Tooling Stack Summary](#17-recommended-tooling-stack-summary)

---

## 1. Containerization

Containerization packages your application and all its dependencies into a single, portable unit. This means "it works on my machine" stops being a problem - your app runs identically everywhere: your laptop, your teammate's laptop, staging, and production.

### Primary Choice: Docker

| | Details |
|---|---|
| **What it does** | Packages your app + dependencies into isolated containers that run anywhere |
| **Why you need it** | Eliminates environment inconsistency, simplifies deployment, makes scaling trivial |
| **Cost** | Free (Docker Desktop is free for personal/small business use) |
| **Learning curve** | Medium - core concepts take a weekend, mastery takes longer |

**How it applies to LawBot:**
```dockerfile
# Example: Your FastAPI backend in a container
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Key Docker concepts to learn:**
- `Dockerfile` - Recipe for building your container image
- `docker-compose.yml` - Define and run multi-container apps (backend + database + redis all together)
- **Volumes** - Persist data (like your vector DB) outside the container
- **Networks** - Let containers communicate securely

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Podman** | Docker-compatible, daemonless container engine by Red Hat. Runs without root privileges, making it more secure by default. Drop-in replacement for Docker CLI. | If you want better security defaults or work in enterprise Linux environments |
| **LXC / LXD** | Linux system containers - like lightweight VMs. Run a full Linux OS inside a container. | When you need a full OS environment, not just app isolation |
| **Nix** | Reproducible package manager and build system. Guarantees identical environments through declarative configuration. | If you want deterministic builds without container overhead |

### Container Orchestration (When You Scale)

When you move beyond a single server and need to run multiple containers across machines:

| Tool | Description | When to Use |
|---|---|---|
| **Docker Compose** | Define and run multi-container apps on a single host. Uses a simple YAML file. | **Start here** - perfect for development and small deployments |
| **Kubernetes (K8s)** | Industry-standard container orchestration platform. Auto-scales, self-heals, manages deployments across clusters. | When you have 10,000+ users and need auto-scaling, high availability |
| **Docker Swarm** | Docker's built-in orchestration. Simpler than Kubernetes, less powerful. | When Compose isn't enough but Kubernetes is overkill |
| **Nomad (HashiCorp)** | Simpler orchestrator that handles containers, VMs, and standalone apps. Less complex than K8s. | If Kubernetes feels too complex for your scale |

**Recommendation for LawBot:** Start with Docker + Docker Compose. Only consider Kubernetes if you reach 10,000+ daily users.

---

## 2. Version Control & Collaboration

Version control tracks every change to your codebase, lets you roll back mistakes, and enables team collaboration without overwriting each other's work. It is non-negotiable for any professional project.

### Primary Choice: Git + GitHub

| | Details |
|---|---|
| **What it does** | Tracks code changes, enables branching/merging, facilitates code review via pull requests |
| **Why you need it** | Collaboration, change history, rollback capability, deployment automation, portfolio showcase |
| **Cost** | Free for public and private repos |
| **Learning curve** | Low-Medium - basics in a day, advanced workflows take practice |

**Essential Git workflow for LawBot:**
```
main (production-ready code)
  └── develop (integration branch)
       ├── feature/add-criminal-law-module
       ├── feature/chat-history
       ├── fix/embedding-timeout
       └── hotfix/api-key-leak
```

**Key practices:**
- **Branch protection** - Prevent direct pushes to `main`; require pull requests
- **Commit messages** - Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`
- **Code review** - All changes reviewed before merging (even if reviewing your own)
- **`.gitignore`** - Never commit `.env` files, API keys, `node_modules`, `__pycache__`

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **GitLab** | Git hosting with built-in CI/CD, issue tracking, container registry, and DevOps platform all in one. Self-hostable. | If you want CI/CD integrated into your Git platform without separate tools |
| **Bitbucket** | Atlassian's Git hosting. Integrates deeply with Jira and Confluence. | If your team uses Jira for project management |
| **Gitea** | Lightweight, self-hosted Git service. Written in Go, minimal resource usage. | If you want full control and want to self-host on a cheap VPS |
| **Azure DevOps** | Microsoft's full DevOps platform with Git repos, CI/CD pipelines, boards, and artifacts. | If you're deploying on Azure or in a Microsoft-heavy environment |

**Recommendation for LawBot:** GitHub. It's the industry standard, best for portfolio visibility, and has the largest ecosystem of integrations.

---

## 3. CI/CD (Continuous Integration / Continuous Deployment)

CI/CD automates your build, test, and deployment pipeline. Every time you push code, it automatically runs tests, checks code quality, builds your app, and deploys it. This catches bugs early and makes releases painless.

### Primary Choice: GitHub Actions

| | Details |
|---|---|
| **What it does** | Automates workflows triggered by Git events (push, pull request, schedule) |
| **Why you need it** | Automated testing on every push, automated deployment, consistency, confidence in releases |
| **Cost** | Free for public repos; 2,000 min/month free for private repos |
| **Learning curve** | Low-Medium - YAML-based configuration |

**Example workflow for LawBot:**
```yaml
# .github/workflows/ci.yml
name: LawBot CI/CD
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install -r requirements.txt
      - run: pytest tests/
      - run: ruff check .    # Linting

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Deploy to production"
```

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **GitLab CI/CD** | Built into GitLab. Configured via `.gitlab-ci.yml`. Powerful pipeline visualization and environments. | If you're already using GitLab for version control |
| **Jenkins** | Self-hosted, open-source automation server. Extremely flexible with 1,800+ plugins. Industry veteran. | If you need maximum customization or must self-host everything |
| **CircleCI** | Cloud-based CI/CD with fast builds, parallelism, and Docker layer caching. | If you need faster build times or advanced caching |
| **AWS CodePipeline** | AWS-native CI/CD. Integrates seamlessly with all AWS services. | If your infrastructure is entirely on AWS |
| **Vercel (auto-deploy)** | Zero-config deployment for Next.js. Every push to GitHub auto-deploys a preview. | **Already using this for your frontend** - no extra setup needed |

**Recommendation for LawBot:** GitHub Actions for the backend pipeline + Vercel auto-deploy for the Next.js frontend. This combo covers everything for free.

---

## 4. Logging & Observability

Logging records what your application is doing at runtime. When something breaks at 2 AM, logs are how you figure out what went wrong. Observability goes further - it's about understanding your system's internal state through logs, metrics, and traces.

### 4.1 Application Logging

### Primary Choice: Python `logging` + Structlog

| | Details |
|---|---|
| **What it does** | Records application events in structured, searchable format |
| **Why you need it** | Debugging, audit trails, performance analysis, error diagnosis |
| **Cost** | Free (built into Python) |
| **Learning curve** | Low |

**Example for LawBot:**
```python
import structlog

logger = structlog.get_logger()

# Structured logging - searchable, parseable
logger.info("legal_query_processed",
    query="can employer delay salary",
    retrieved_chunks=5,
    response_time_ms=1230,
    llm_model="gemini-2.0-flash",
    tokens_used=1450,
    confidence_score=0.87
)
```

**What to log in LawBot:**
- Every user query (anonymized)
- LLM API call duration and token usage
- Retrieval scores and chunk counts
- Errors and exceptions with full stack traces
- API rate limit warnings

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Loguru** | Drop-in replacement for Python's logging module. Simpler API, colored output, automatic rotation. One import, zero config. | If you want dead-simple logging without configuration boilerplate |
| **Python `logging` (stdlib)** | Built-in logging module. No dependencies, well-documented, universally understood. | For the simplest possible setup with no extra dependencies |
| **Pino (Node.js)** | Extremely fast JSON logger for Node.js. Minimal overhead. | If your backend is Node.js/Next.js API routes |
| **Winston (Node.js)** | Feature-rich Node.js logger with transports (file, console, HTTP, database). | If you need flexible log routing in a Node.js backend |

### 4.2 Log Aggregation & Search

When your app runs in production, you need a central place to view, search, and analyze logs from all services.

| Tool | Description | Cost | When to Use |
|---|---|---|---|
| **Grafana Loki** | Log aggregation system designed to be cost-effective. Indexes metadata, not full text. Pairs with Grafana dashboards. | Free (self-hosted) or Grafana Cloud free tier | **Recommended** - lightweight, pairs with Grafana for dashboards |
| **ELK Stack (Elasticsearch + Logstash + Kibana)** | Industry-standard log aggregation. Elasticsearch indexes full text for powerful search. Kibana provides visualization. | Free (self-hosted) but resource-heavy | If you need powerful full-text search across logs |
| **Betterstack (formerly Logtail)** | Cloud-hosted log management with live tail, alerting, and dashboards. | Free tier: 1GB/month | If you want zero-setup cloud logging |
| **Datadog** | Full observability platform (logs, metrics, traces, APM). Enterprise-grade. | Free tier limited; paid from $15/host/month | If you're at production scale and need everything in one platform |

**Recommendation for LawBot:** Start with Structlog/Loguru writing to files. Add Grafana Loki when you deploy to production.

### 4.3 LLM-Specific Observability

Since LawBot is an LLM application, you need specialized monitoring for AI-specific metrics.

| Tool | Description | Cost |
|---|---|---|
| **Langfuse** | Open-source LLM observability. Tracks prompts, completions, latency, cost, user feedback. Self-hostable. | Free (self-hosted) or cloud free tier |
| **LangSmith** | LangChain's observability platform. Tracing, evaluation, dataset management. | Free tier: 5,000 traces/month |
| **Helicone** | LLM proxy that logs all API calls. One-line integration. Cost tracking, caching, rate limiting. | Free tier: 100K requests/month |
| **Weights & Biases (W&B)** | ML experiment tracking. Track prompt iterations, evaluation scores, model comparisons. | Free for personal use |

**Recommendation for LawBot:** Langfuse. It's open-source, purpose-built for RAG applications, and tracks exactly what matters: retrieval quality, LLM costs, response accuracy, and user feedback.

---

## 5. API Documentation

API documentation describes your backend endpoints so that frontend developers (or future you) know exactly how to interact with your service. Professional APIs always have interactive documentation.

### Primary Choice: FastAPI Auto-Docs (Swagger/OpenAPI)

| | Details |
|---|---|
| **What it does** | Automatically generates interactive API docs from your Python type hints |
| **Why you need it** | Frontend-backend contract, testing endpoints in-browser, professional presentation |
| **Cost** | Free (built into FastAPI) |
| **Learning curve** | Zero - it's automatic |

**Example:**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="LawBot API", version="1.0.0")

class ChatRequest(BaseModel):
    query: str
    session_id: str | None = None

class ChatResponse(BaseModel):
    answer: str
    sources: list[dict]
    confidence: float

@app.post("/api/chat", response_model=ChatResponse)
async def chat(request: ChatRequest):
    """Process a legal question and return an answer with citations."""
    ...
```

FastAPI auto-generates interactive docs at `/docs` (Swagger UI) and `/redoc` (ReDoc).

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Swagger UI / OpenAPI** | The standard for REST API documentation. Interactive, try-it-out interface. Language-agnostic. | If your backend isn't FastAPI but you still want interactive docs |
| **Redoc** | Beautiful, responsive API docs from OpenAPI spec. Three-panel design. | If you want cleaner-looking docs than Swagger UI |
| **Postman** | API development platform with documentation, testing, and collaboration. Publish docs as a web page. | If your team uses Postman for API testing already |
| **Stoplight** | Visual API design and documentation platform. Design-first approach. | If you want to design your API before coding it |

**Recommendation for LawBot:** FastAPI's built-in docs. You get Swagger UI and ReDoc for free with zero extra effort.

---

## 6. Environment & Secret Management

Secrets (API keys, database passwords, tokens) must NEVER be committed to Git. Environment management tools keep secrets secure and make configuration consistent across environments (dev, staging, production).

### Primary Choice: `.env` files + python-dotenv (Development) / Cloud Secrets (Production)

| | Details |
|---|---|
| **What it does** | Stores configuration outside your code; loads secrets from environment variables |
| **Why you need it** | Security (no API keys in Git), flexibility (different configs per environment) |
| **Cost** | Free |
| **Learning curve** | Low |

**Example `.env` file for LawBot:**
```env
# .env (NEVER commit this file)
GEMINI_API_KEY=your-key-here
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_KEY=your-key-here
DATABASE_URL=postgresql://user:pass@host:5432/lawbot
REDIS_URL=redis://localhost:6379
```

**Critical rule:** Add `.env` to your `.gitignore` immediately. Commit a `.env.example` file (with placeholder values) so others know what variables are needed.

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Doppler** | Centralized secret management platform. Syncs secrets across environments, CI/CD, and team members. | When you have a team and need to share secrets securely |
| **HashiCorp Vault** | Enterprise-grade secret management. Dynamic secrets, encryption-as-a-service, access control. | If you need audit trails, automatic secret rotation, or enterprise compliance |
| **AWS Secrets Manager** | AWS-native secret storage with automatic rotation and fine-grained IAM permissions. | If you're deployed on AWS |
| **Infisical** | Open-source secret management. Dashboard, CLI, SDKs. Self-hostable. | If you want Doppler-like features but open-source and free |
| **1Password (Developer)** | Store secrets in 1Password vaults. CLI integration, inject secrets at runtime. | If you already use 1Password for team password management |

**Recommendation for LawBot:** `.env` + `python-dotenv` for development. When you go to production, use your hosting platform's built-in secret management (Vercel Environment Variables, Railway Variables, etc.).

---

## 7. Testing Frameworks

Testing ensures your code works correctly and continues working as you make changes. Without tests, every change is a gamble. Professional projects have automated tests that run on every commit.

### 7.1 Backend Testing (Python)

### Primary Choice: Pytest

| | Details |
|---|---|
| **What it does** | Python testing framework with fixtures, parameterization, plugins, and beautiful output |
| **Why you need it** | Catch bugs before users do, confidence in refactoring, requirement documentation |
| **Cost** | Free |
| **Learning curve** | Low |

**Example tests for LawBot:**
```python
# test_retrieval.py
def test_retrieves_relevant_chunks():
    results = retrieve("can employer delay salary", top_k=5)
    assert len(results) == 5
    assert any("Shop and Office" in r.text for r in results)

def test_empty_query_handled():
    results = retrieve("", top_k=5)
    assert results == []

# test_response.py
def test_response_includes_citation():
    response = generate_answer("what is theft in Sri Lanka")
    assert "Penal Code" in response.answer
    assert len(response.sources) > 0
```

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **unittest** | Python's built-in testing framework. Class-based, no dependencies needed. | If you want zero dependencies and are comfortable with class-based tests |
| **Hypothesis** | Property-based testing. Automatically generates test cases to find edge cases you'd never think of. | For testing data processing, chunking logic, or input validation |

### 7.2 Frontend Testing (Next.js/React)

| Tool | Description | When to Use |
|---|---|---|
| **Vitest** | Vite-native test runner. Fast, Jest-compatible API. Works great with Next.js. | **Recommended** for unit/component tests |
| **Jest** | Facebook's testing framework. Mature, well-documented, huge ecosystem. | Industry standard, slightly slower than Vitest |
| **React Testing Library** | Test React components by simulating user interactions, not implementation details. | **Use alongside Vitest/Jest** for component testing |
| **Playwright** | End-to-end browser testing by Microsoft. Tests real user flows across browsers. | For testing full user journeys (ask question → see answer → view citation) |
| **Cypress** | End-to-end testing with time-travel debugging and visual test runner. | Alternative to Playwright; better developer experience, less cross-browser support |

### 7.3 RAG/LLM Evaluation

| Tool | Description | When to Use |
|---|---|---|
| **RAGAS** | Framework for evaluating RAG pipelines. Measures faithfulness, relevance, correctness. | **Recommended** - purpose-built for evaluating RAG systems like LawBot |
| **DeepEval** | LLM evaluation framework with 14+ metrics. CI/CD integration. | Alternative to RAGAS with more metric options |
| **Promptfoo** | Test and evaluate LLM outputs. Compare prompts, models, and configurations side-by-side. | For prompt engineering iteration and A/B testing |

**Recommendation for LawBot:** Pytest (backend) + Vitest + React Testing Library (frontend) + RAGAS (RAG evaluation).

---

## 8. Code Quality & Linting

Linters and formatters enforce consistent code style automatically. They catch bugs, prevent style arguments, and make code reviews focus on logic instead of formatting. Professional teams never ship code without linting.

### 8.1 Python

| Tool | Description | When to Use |
|---|---|---|
| **Ruff** | Extremely fast Python linter and formatter (written in Rust). Replaces Flake8, isort, Black, and dozens of other tools in one. | **Recommended** - it's 10-100x faster than alternatives and does everything |
| **Black** | Opinionated Python code formatter. "Any color you like, as long as it's black." Zero configuration. | If you only need formatting and prefer the most established tool |
| **Flake8** | Python linting tool. Checks for style and logical errors. | Legacy choice - Ruff covers everything Flake8 does |
| **mypy** | Static type checker for Python. Catches type errors before runtime. | **Use alongside Ruff** - catches a different class of bugs |
| **Pylint** | Comprehensive Python linter. More opinionated, more checks, slower. | If you want maximum strictness |

### 8.2 JavaScript/TypeScript (Frontend)

| Tool | Description | When to Use |
|---|---|---|
| **ESLint** | The standard JavaScript/TypeScript linter. Pluggable, configurable. | **Recommended** - industry standard, works with Next.js out of the box |
| **Prettier** | Opinionated code formatter for JS/TS/HTML/CSS/JSON/Markdown. | **Use alongside ESLint** - ESLint checks logic, Prettier formats |
| **Biome** | Fast linter and formatter (written in Rust). Aims to replace ESLint + Prettier. | If you want a single, faster tool |
| **oxlint** | Extremely fast JavaScript/TypeScript linter written in Rust. | If speed is your priority and you don't need extensive plugin ecosystem |

### 8.3 Pre-commit Hooks

Run linters automatically before every commit so bad code never enters the repository:

| Tool | Description |
|---|---|
| **Husky** | Git hooks manager for Node.js projects. Run linters/tests before commits. |
| **pre-commit** | Language-agnostic Git hook framework. Supports Python, JS, YAML, JSON hooks. |
| **lint-staged** | Run linters only on staged files (faster than linting everything). Pairs with Husky. |

**Recommendation for LawBot:** Ruff + mypy (Python) + ESLint + Prettier (frontend) + pre-commit hooks.

---

## 9. Reverse Proxy & Web Server

A reverse proxy sits in front of your application, handling SSL/TLS termination, load balancing, rate limiting, and serving static files. It's the gatekeeper between the internet and your app.

### Primary Choice: Nginx

| | Details |
|---|---|
| **What it does** | Routes traffic, terminates SSL, load balances, serves static files, rate limits |
| **Why you need it** | Security (don't expose your app directly), performance, SSL certificates, request routing |
| **Cost** | Free (open source) |
| **Learning curve** | Medium |

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Caddy** | Modern web server with automatic HTTPS. Zero-config SSL via Let's Encrypt. Simple config file. | **Strong alternative** - much simpler than Nginx, automatic SSL is a killer feature |
| **Traefik** | Cloud-native reverse proxy. Auto-discovers services in Docker/Kubernetes. Dynamic configuration. | If you're using Docker Compose or Kubernetes and want auto-discovery |
| **Apache (httpd)** | The original web server. Mature, well-documented, `.htaccess` support. | Legacy applications or shared hosting environments |
| **Cloudflare Tunnel** | Expose your local server to the internet without port forwarding. Free SSL, DDoS protection. | If you're self-hosting and don't want to manage SSL or open ports |

**Recommendation for LawBot:** If self-hosting, use Caddy (simplest) or Nginx (most documented). If using Vercel/Railway, this is handled for you automatically.

---

## 10. Process Management

Process managers keep your application running, restart it if it crashes, and manage multiple processes. Essential for production servers.

### Primary Choice: Systemd (Linux) or PM2 (Node.js)

| Tool | Description | When to Use |
|---|---|---|
| **Systemd** | Linux's init system. Manages services, auto-restart, logging. Built into every modern Linux distro. | **Recommended for Python/FastAPI** on a Linux VPS |
| **PM2** | Node.js process manager. Clustering, monitoring, log management, zero-downtime reload. | **Recommended for Next.js** if not using Vercel |
| **Supervisor** | Python-based process manager. Simple config, reliable. | If you prefer Python tooling or need to manage multiple processes simply |
| **Gunicorn** | Python WSGI/ASGI HTTP server. Manages worker processes for your FastAPI app. | **Use alongside Systemd** - Gunicorn manages workers, Systemd manages Gunicorn |
| **Docker (restart policy)** | Docker's built-in restart policies (`--restart=always`). | If your app is containerized, Docker handles restarts |

**Recommendation for LawBot:** If containerized (recommended), Docker's restart policy is sufficient. Otherwise, Systemd + Gunicorn/Uvicorn for the FastAPI backend.

---

## 11. Database Migration Tools

Migration tools track changes to your database schema over time, just like Git tracks code changes. They ensure your database schema stays in sync with your code across all environments.

### Primary Choice: Alembic (for SQLAlchemy/FastAPI)

| | Details |
|---|---|
| **What it does** | Generates and runs versioned database schema migrations |
| **Why you need it** | Track schema changes in Git, deploy database changes safely, roll back if needed |
| **Cost** | Free |
| **Learning curve** | Low-Medium |

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Prisma Migrate** | Type-safe database toolkit with auto-generated migrations. Excellent DX. | If your backend is Node.js/TypeScript |
| **Drizzle ORM** | Lightweight TypeScript ORM with migration support. SQL-like syntax. | If you want a lighter alternative to Prisma for Node.js |
| **Supabase Migrations** | Built-in migration support via Supabase CLI. | **If you're using Supabase** - no extra tool needed |
| **Flyway** | Java-based, SQL-first migration tool. Works with any language. | If you prefer writing raw SQL migrations |
| **Django Migrations** | Built into Django. Auto-generates migrations from model changes. | If you switch to Django instead of FastAPI |

**Recommendation for LawBot:** Supabase Migrations (since you're already using Supabase). Add Alembic if you move to a standalone PostgreSQL setup.

---

## 12. Monitoring & Alerting

Monitoring tracks system health (CPU, memory, response times, error rates) and alerting notifies you when something goes wrong - before your users notice.

### Primary Choice: Grafana + Prometheus

| | Details |
|---|---|
| **What it does** | Prometheus collects metrics; Grafana visualizes them in dashboards and sends alerts |
| **Why you need it** | Know when your app is slow, running out of memory, or throwing errors |
| **Cost** | Free (self-hosted) or Grafana Cloud free tier (10K metrics, 50GB logs) |
| **Learning curve** | Medium |

**Key metrics to track for LawBot:**
- API response time (p50, p95, p99)
- LLM API latency and token usage
- Error rates by endpoint
- Vector search latency
- Active users and queries per minute
- Database connection pool usage

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Uptime Kuma** | Self-hosted uptime monitoring with beautiful dashboards. Monitors HTTP, TCP, DNS, and more. Sends alerts via Slack, Discord, email. | **Recommended for starting out** - simple, free, covers the basics |
| **Datadog** | Full observability platform. Logs, metrics, traces, APM, RUM, security - everything. | Enterprise-scale with budget for monitoring |
| **New Relic** | Application performance monitoring (APM). Code-level visibility, distributed tracing. | If you want deep code-level performance insights |
| **Better Stack** | Modern monitoring platform. Uptime monitoring, incident management, status pages. | If you want a polished, managed monitoring solution |

**Recommendation for LawBot:** Start with Uptime Kuma (simple, self-hosted). Add Grafana + Prometheus when you need detailed metrics.

---

## 13. Error Tracking

Error tracking captures, groups, and alerts you about runtime errors with full context (stack traces, user info, environment). Different from logging - error trackers are specifically designed to make debugging production issues fast.

### Primary Choice: Sentry

| | Details |
|---|---|
| **What it does** | Captures errors in real-time with stack traces, breadcrumbs, user context, and release tracking |
| **Why you need it** | Know instantly when your app breaks in production, with enough context to fix it |
| **Cost** | Free tier: 5K errors/month (more than enough to start) |
| **Learning curve** | Low - SDK integration takes minutes |

**Integration example:**
```python
# One-time setup in your FastAPI app
import sentry_sdk
sentry_sdk.init(dsn="your-dsn-here", traces_sample_rate=0.1)
```

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **GlitchTip** | Open-source, self-hosted Sentry alternative. Sentry-compatible SDK. | If you want Sentry's features but fully self-hosted and free |
| **Bugsnag** | Error monitoring with stability scoring. Tracks error impact on user sessions. | If you want a managed alternative to Sentry |
| **Highlight.io** | Open-source full-stack monitoring: error tracking + session replay + logging. | If you want error tracking combined with session replay |
| **Rollbar** | Real-time error tracking with AI-assisted grouping and automated fixes suggestions. | If you want AI-powered error analysis |

**Recommendation for LawBot:** Sentry free tier. It's the industry standard, integrates with Python and Next.js, and the free tier is generous.

---

## 14. Task Queues & Background Jobs

Task queues handle work that shouldn't block your API response: sending emails, processing PDFs, re-indexing documents, generating embeddings. The user gets an instant response while heavy work happens in the background.

### Primary Choice: Celery + Redis

| | Details |
|---|---|
| **What it does** | Distributes background tasks across worker processes. Redis serves as the message broker. |
| **Why you need it** | PDF processing, embedding generation, and document re-indexing shouldn't block API responses |
| **Cost** | Free (open source) |
| **Learning curve** | Medium |

**LawBot use cases for background tasks:**
- Processing uploaded legal PDFs (extract text, chunk, generate embeddings)
- Periodic re-indexing of the vector database
- Sending email notifications
- Generating usage reports

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **ARQ** | Lightweight async task queue for Python. Built on Redis and asyncio. Much simpler than Celery. | **Recommended if using FastAPI** - async-native, simpler API |
| **Dramatiq** | Alternative to Celery with a simpler API and better defaults. | If Celery feels too complex |
| **BullMQ** | Redis-based queue for Node.js. Robust, well-maintained. | If your background jobs are in the Node.js backend |
| **Huey** | Lightweight Python task queue. Minimal dependencies. | If you want the simplest possible task queue |
| **RQ (Redis Queue)** | Simple Python task queue backed by Redis. Less features than Celery, much simpler. | If you just need basic background tasks |

**Recommendation for LawBot:** ARQ (async, simple, pairs perfectly with FastAPI + Redis).

---

## 15. Infrastructure as Code

Infrastructure as Code (IaC) defines your servers, databases, networks, and cloud resources in version-controlled configuration files instead of clicking through cloud provider dashboards. Reproducible, reviewable, and reversible.

### Primary Choice: Terraform

| | Details |
|---|---|
| **What it does** | Defines cloud infrastructure in declarative config files. Supports all major cloud providers. |
| **Why you need it** | Reproducible environments, disaster recovery, infrastructure versioning |
| **Cost** | Free (open source) |
| **Learning curve** | Medium-High |

### Alternatives

| Tool | Description | When to Use Instead |
|---|---|---|
| **Pulumi** | IaC using real programming languages (Python, TypeScript, Go) instead of a custom DSL. | If you prefer writing Python/TypeScript over Terraform's HCL language |
| **AWS CDK** | Define AWS infrastructure using TypeScript, Python, Java. High-level constructs. | If you're all-in on AWS |
| **Ansible** | Configuration management and automation. Agentless, uses SSH. Good for server setup. | If you need to configure servers (install packages, edit configs) not just create them |
| **Docker Compose** | Defines multi-container environments in YAML. | **Good enough for LawBot initially** - defines your whole stack in one file |

**Recommendation for LawBot:** Docker Compose for now. Consider Terraform only when you need multi-server or multi-cloud infrastructure.

---

## 16. Security Scanning

Security scanning tools automatically detect vulnerabilities in your code and dependencies before they reach production. Given that LawBot handles potentially sensitive legal queries, security is critical.

### 16.1 Dependency Scanning

| Tool | Description | Cost |
|---|---|---|
| **Dependabot** | GitHub-native. Automatically creates PRs to update vulnerable dependencies. | Free (built into GitHub) |
| **Snyk** | Scans dependencies, containers, and IaC for vulnerabilities. Developer-friendly. | Free tier: 200 tests/month |
| **pip-audit** | Audits Python dependencies against known vulnerability databases. | Free |
| **npm audit** | Built into npm. Scans Node.js dependencies for known vulnerabilities. | Free (built into npm) |

### 16.2 Code Scanning (SAST)

| Tool | Description | Cost |
|---|---|---|
| **GitHub CodeQL** | Semantic code analysis. Finds vulnerabilities like SQL injection, XSS, and more. | Free for public repos |
| **Bandit** | Python-specific security linter. Finds common security issues in Python code. | Free |
| **Semgrep** | Fast, customizable static analysis. Supports many languages. Write custom rules. | Free tier generous |
| **SonarQube** | Comprehensive code quality and security platform. Bugs, vulnerabilities, code smells. | Free Community Edition |

### 16.3 LLM-Specific Security

| Tool / Practice | Description |
|---|---|
| **Prompt injection testing** | Test your system prompt against injection attacks. Use tools like Garak or manual testing. |
| **Input sanitization** | Strip/escape potentially malicious input before sending to the LLM. |
| **Output validation** | Verify LLM responses don't contain harmful content or leak system prompts. |
| **Rate limiting** | Prevent abuse of your LLM API (expensive to you, potentially harmful). |

**Recommendation for LawBot:** Enable Dependabot (free, automatic) + Bandit for Python + npm audit for frontend + rate limiting on all API endpoints.

---

## 17. Recommended Tooling Stack Summary

### For CV/Portfolio Project (Start Here)

| Category | Tool | Why |
|---|---|---|
| **Containerization** | Docker + Docker Compose | Standard, portable, consistent |
| **Version Control** | Git + GitHub | Portfolio visibility, CI/CD integration |
| **CI/CD** | GitHub Actions + Vercel | Free, automated, zero-config for Next.js |
| **Logging** | Loguru or Structlog | Simple, structured, no setup |
| **LLM Observability** | Langfuse (free tier) | Track RAG quality and LLM costs |
| **API Docs** | FastAPI auto-docs | Free, zero effort |
| **Secrets** | `.env` + python-dotenv | Simple, effective |
| **Testing** | Pytest + Vitest | Industry standard |
| **Linting** | Ruff + ESLint + Prettier | Fast, comprehensive |
| **Error Tracking** | Sentry (free tier) | Instant error notifications |
| **Security** | Dependabot + Bandit | Free, automatic |
| **DB Migrations** | Supabase Migrations | Already in your stack |

### For Production (When You Scale)

| Category | Tool | Why |
|---|---|---|
| **Containerization** | Docker + Kubernetes | Auto-scaling, high availability |
| **Version Control** | Git + GitHub (or GitLab) | Team collaboration, code review |
| **CI/CD** | GitHub Actions (full pipeline) | Build, test, deploy automation |
| **Logging** | Structlog + Grafana Loki | Centralized, searchable logs |
| **LLM Observability** | Langfuse (self-hosted) | Full control, no data limits |
| **Monitoring** | Grafana + Prometheus | Dashboards, alerting, metrics |
| **Error Tracking** | Sentry (paid) or GlitchTip | Full error context and alerting |
| **Secrets** | HashiCorp Vault or Doppler | Centralized, audited, rotated |
| **Testing** | Pytest + RAGAS + Playwright | Unit + RAG eval + E2E |
| **Task Queue** | ARQ + Redis | Background PDF processing, embedding generation |
| **IaC** | Terraform | Reproducible infrastructure |
| **Security** | Snyk + CodeQL + Semgrep | Multi-layer vulnerability detection |
| **Reverse Proxy** | Caddy or Nginx | SSL, load balancing, rate limiting |

---

## Quick Reference: Learning Resources

| Tool | Best Resource |
|---|---|
| Docker | NetworkChuck (YouTube) + `docs.docker.com/get-started` |
| Git | `skills.github.com` (interactive) |
| GitHub Actions | `docs.github.com/en/actions/quickstart` |
| Pytest | `docs.pytest.org/en/stable/getting-started.html` |
| Ruff | `docs.astral.sh/ruff` |
| Sentry | `docs.sentry.io/platforms/python/integrations/fastapi/` |
| Nginx | DigitalOcean tutorials (search "nginx ubuntu") |
| Terraform | `developer.hashicorp.com/terraform/tutorials` |
| Grafana | `grafana.com/tutorials` |
| Langfuse | `langfuse.com/docs` |

---

> **Remember:** You don't need all of these on day one. Start with Git + Docker + logging + linting. Add CI/CD when you push to production. Add monitoring, error tracking, and security scanning as your user base grows. Each tool solves a specific problem - add it when you have that problem.

---
*This tooling guide was compiled on March 11, 2026, as a companion to the LawBot R&D Report. Tool recommendations are based on current industry standards and may evolve.*
