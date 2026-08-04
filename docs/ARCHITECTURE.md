# Architecture

```mermaid
flowchart LR
    U["Product team"] --> W["Next.js Web"]
    W --> A["FastAPI"]
    A --> Q["Redis / Celery queue"]
    Q --> K["Evidence collectors"]
    K --> S["Public and authorized sources"]
    Q --> M["Five-stage Agent workflow"]
    M --> D["Data quality and scoring"]
    D --> P[("PostgreSQL / SQLite")]
    P --> R["Opportunity and report center"]
    R --> E["PDF / Word / Excel / Markdown"]
```

## Runtime components

- **Web** keeps browser traffic same-origin and proxies `/api` to the API.
- **API** owns authentication, authorization, quotas, task lifecycle and reads.
- **Worker** collects evidence and runs Agent stages outside request lifetimes.
- **Database** persists accounts, tasks, evidence, reports and Agent traces.
- **Redis** carries distributed jobs and cooperative cancellation state.

## Evidence boundary

Collectors return structured rows with source metadata and direct URLs where
available. The Agent workflow receives a bounded evidence context. Missing or
guarded sources are represented as quality gaps rather than fabricated rows.

## Agent stages

The first three specialist stages can run in parallel within configured limits.
Their outputs feed the innovation stage; evidence and innovation then feed the
scoring/report stage. Each stage has bounded JSON output, timeout handling,
usage accounting and budget checks.

## Deployment topology

Production uses three containers from this repository:

1. Next.js web service with a public HTTPS domain.
2. FastAPI service reachable by the web service.
3. Celery worker without a public domain.

The API and worker share PostgreSQL, Redis, the authentication secret and model
configuration. See `RAILWAY.md` for exact settings.
