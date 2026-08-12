<p align="center">
  <img src="https://avatars.githubusercontent.com/u/176024398?s=200&v=4" width="120" alt="FinMarketWorld">
</p>

<h1 align="center">FinMarketWorld</h1>

<p align="center">
  Financial technology platform for banking products, financial services and digital applications.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/Nuxt-00DC82?logo=nuxt&logoColor=white" alt="Nuxt">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-FF4438?logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white" alt="Argo CD">
</p>

---

## About FinMarketWorld

FinMarketWorld develops financial technology for discovering, comparing and accessing banking and financial products.

The platform brings together financial institutions, products, exchange rates, financial content and digital application flows in a multi-tenant architecture designed to support multiple markets and localized experiences.

Core platform capabilities include:

- banking and financial product discovery;
- product comparison;
- exchange rates;
- financial news and content;
- digital applications;
- authentication and identity integrations;
- analytics and event tracking;
- multi-language and multi-tenant delivery;
- automated data processing and AI-assisted services.

---

## Platform Architecture

FinMarketWorld is built as a multi-tenant platform with a clear separation between the public experience, application services, data layer and infrastructure.

```mermaid
flowchart LR
    U["Users"]

    subgraph PLATFORM["FinMarket Platform"]
        F["Nuxt 3<br/>Web Platform"]
        B["Laravel<br/>Application & API"]
        W["Background<br/>Workers"]

        F --> B
        B --> W
    end

    subgraph DATA["Data & Runtime"]
        P[("PostgreSQL")]
        R[("Redis")]
    end

    subgraph EXT["Integrations"]
        I["Financial &<br/>Identity Services"]
    end

    U --> F

    B --> P
    B --> R
    W --> R
    B --> I
```

The platform is designed to support multiple markets, languages and financial services while sharing a common application and infrastructure foundation.

---

## Technology

| Area | Technology |
|---|---|
| Backend | Laravel · PHP |
| Public frontend | Nuxt 3 · Vue 3 · TypeScript |
| Database | PostgreSQL |
| Cache | Redis |
| Queues | Redis · Laravel Workers |
| Containers | Docker |
| Orchestration | Kubernetes |
| GitOps | Argo CD |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry |
| Cloud Infrastructure | DigitalOcean |

---

## Delivery

FinMarketWorld follows a GitOps-based delivery model.

```mermaid
flowchart LR
    CODE["Application<br/>Repository"]
    ACTIONS["GitHub<br/>Actions"]
    GHCR["Container<br/>Registry"]
    GITOPS["GitOps<br/>Repository"]
    ARGO["Argo CD"]
    K8S["Kubernetes"]

    CODE --> ACTIONS
    ACTIONS --> GHCR
    ACTIONS --> GITOPS
    GITOPS --> ARGO
    ARGO --> K8S
    GHCR --> K8S
```

Application releases are built as immutable container images and deployed through declarative Kubernetes configuration.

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
Infrastructure services and credentials are kept private and access is explicitly controlled.

**Infrastructure as Code**  
Runtime infrastructure is defined declaratively and versioned.

**GitOps delivery**  
Hosted environments converge toward a Git-managed desired state.

**Immutable releases**  
Application releases are built as versioned container images.

**Environment isolation**  
Development, staging and production have clearly separated responsibilities.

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
task local status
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
