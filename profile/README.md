<p align="center">
  <img src="https://avatars.githubusercontent.com/u/176024398?s=200&v=4" width="120" alt="FinMarketWorld">
</p>

<h1 align="center">FinMarketWorld</h1>

<p align="center">
  Financial technology platform for banking products, financial services and digital applications.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel_13-FF2D20?logo=laravel&logoColor=white" alt="Laravel 13">
  <img src="https://img.shields.io/badge/PHP_8.3-777BB4?logo=php&logoColor=white" alt="PHP 8.3">
  <img src="https://img.shields.io/badge/Nuxt_3-00DC82?logo=nuxt&logoColor=white" alt="Nuxt 3">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/Redis_7-FF4438?logo=redis&logoColor=white" alt="Redis 7">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white" alt="Argo CD">
</p>

---

## About FinMarketWorld

FinMarketWorld develops financial technology for discovering, comparing and accessing banking and financial products.

The platform brings together financial institutions, products, exchange rates, financial content and digital application flows in a multi-tenant architecture designed to support multiple markets and localized experiences.

Core platform capabilities include:

- banking and financial product discovery — cards, credits, deposits, mortgages;
- product comparison;
- bank and central-bank exchange rates with a currency converter;
- financial news and editorial content;
- digital applications with identity verification;
- authentication and identity integrations;
- analytics and event tracking;
- multi-language and multi-tenant delivery;
- automated data processing and AI-assisted services (semantic search, data extraction).

---

## Platform Architecture

FinMarketWorld is built as a multi-tenant financial platform designed to support multiple markets, languages and financial services from a shared technology foundation.

The platform combines:

- **Nuxt 3** for server-rendered public applications;
- **Laravel 13** for APIs, business logic, admin panels and integrations;
- **PostgreSQL 16 with pgvector** — a separate database for every market, plus vector search;
- **Redis** for caching, queues, sessions and distributed coordination;
- **Background workers** for asynchronous processing;
- **External integrations** for financial, identity and supporting services.

The public frontend never talks to the backend API directly from the browser: server-side requests are signed, and every market's data stays isolated in its own database.

Staging and production workloads run on Kubernetes and are delivered through a GitOps workflow with Argo CD.

---

## Technology

| Area | Technology |
|---|---|
| Backend | Laravel 13 · PHP 8.3 |
| Public frontend | Nuxt 3 · Vue 3 · TypeScript (SSR) |
| Database | PostgreSQL 16 · pgvector |
| Cache | Redis 7 |
| Queues | Redis · Laravel Workers |
| Multi-tenancy | Database per market |
| Containers | Docker |
| Orchestration | Kubernetes |
| GitOps | Argo CD |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry |
| Cloud Infrastructure | DigitalOcean |
| Observability | VictoriaMetrics · Grafana |

---

## Delivery

FinMarketWorld follows a GitOps-based delivery model. Every change is promoted through staging before it reaches production.

```mermaid
flowchart LR
    PR["Pull request"]
    CI["CI<br/>tests · static analysis · code style"]
    STG["Staging<br/>release"]
    PROD["Production<br/>release"]
    GHCR["Container<br/>Registry"]
    GITOPS["GitOps<br/>Repository"]
    ARGO["Argo CD"]
    K8S["Kubernetes"]

    PR --> CI --> STG --> PROD
    STG --> GHCR
    PROD --> GHCR
    STG --> GITOPS
    PROD --> GITOPS
    GITOPS --> ARGO --> K8S
    GHCR --> K8S
```

Application releases are built as immutable container images from a green commit and deployed through declarative Kubernetes configuration.

---

## Environments

The platform uses separate runtime models for development and hosted environments.

```text
Local Development
└── Docker Compose

Staging
└── Kubernetes
    └── GitOps + Argo CD

Production
└── Kubernetes
    └── GitOps + Argo CD
```

This keeps local development convenient while maintaining reproducible staging and production infrastructure.

---

## Multi-Tenant Platform

FinMarketWorld is designed around a multi-tenant architecture.

Each market can provide its own:

```text
Domain
├── Database
├── Languages
├── Financial institutions
├── Products
├── Exchange rates
├── Content
├── Applications
└── Integrations
```

while sharing the underlying platform and infrastructure.

---

## Engineering Principles

We build the platform around several core principles:

**Security by default**  
Infrastructure services and credentials are kept private, access is explicitly controlled, and personal data is encrypted at rest.

**Quality gates**  
Every change passes automated tests, static analysis and code-style checks before it can be released.

**Infrastructure as Code**  
Runtime infrastructure is defined declaratively and versioned.

**GitOps delivery**  
Hosted environments converge toward a Git-managed desired state.

**Immutable releases**  
Application releases are built as versioned container images.

**Environment isolation**  
Development, staging and production have clearly separated responsibilities; changes are verified on staging first.

**Up-to-date dependencies**  
Frameworks and libraries are kept on supported versions and audited for known vulnerabilities.

**Observability**  
Application health, workloads, queues and deployments can be inspected throughout the platform.

**Automation**  
Repetitive deployment and operational processes are automated wherever practical.

---

## Repositories

FinMarketWorld projects are organized by responsibility.

| Repository | Responsibility |
|---|---|
| `FinMarket` | Main FinMarket application |
| `gitops` | Kubernetes and GitOps desired state |
| `McpService` | MCP-based services and integrations |

Some repositories are private and available only to authorized organization members.

---

## Development

The main application provides a project CLI for common development and operational workflows.

```bash
task local up
task local status
task local artisan "test --parallel"
```

Local development runs through Docker Compose.

Hosted environments run on Kubernetes and are managed through GitOps and Argo CD.

Detailed engineering and operational documentation is maintained inside the relevant repositories.

---

## Security

FinMarketWorld repositories must never expose:

```text
Application secrets
Database passwords
API tokens
OAuth client secrets
Private keys
Cloud credentials
Production credentials
```

Sensitive runtime configuration is managed through the appropriate environment-specific secret-management mechanisms.

If you discover a potential security issue, please report it privately rather than opening a public issue.

---

<p align="center">
  <strong>FinMarketWorld</strong>
</p>

<p align="center">
  Building financial technology for modern digital markets.
</p>
