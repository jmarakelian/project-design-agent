---
name: backend-api-design
description: Domain track for backend services, APIs, event-driven/data pipelines, and developer SDKs. Covers API contracts, versioning, data consistency, security, and observability.
---

# Backend, API & SDK Design (Standalone or Companion Skill)

Can be used in two ways:
1. **Standalone `domainTrack`** (`projectDNA.medium` is `backend-api`): Writes to standard `docs/design/` files (`RESEARCH.md`, `OUTLINE.md`, `DESIGN_DOC.md`, `FEATURE_MATRIX.md`, `ROADMAP.md`).
2. **Attachable Companion Skill** (`"backendAttached": true` alongside any locked primary domain such as `game-design`, `mobile-app-design`, `app-product-design`, `ai-product-design`, or `plugin-tool-design`):
   - **Never overwrite** the primary domain's `docs/design/*.md` files.
   - Write all backend-specific deliverables to **`docs/design/backend/`**:
     - `docs/design/backend/BACKEND_DESIGN.md` — API contracts, data schema, auth/multi-tenancy, async/webhooks, SLAs & observability.
     - `docs/design/backend/BACKEND_FEATURE_MATRIX.md` — Endpoints, background jobs, security/rate-limit items, and acceptance criteria.
     - `docs/design/backend/BACKEND_ROADMAP.md` — Backend milestones aligned with the primary project's `docs/design/ROADMAP.md`.
   - Add those `docs/design/backend/...` paths to `artifacts` in `.project-design/state.json`.

## Domain Lenses

### 1. API & Contract Design
- **Interface & Ergonomics:** Resource/operation naming, consistent request/response & error envelopes (machine-readable codes + actionable messages), pagination, filtering, and idempotency keys for mutating endpoints.
- **Versioning & Compatibility:** URL/header versioning, deprecation windows, non-breaking schema evolution, and SDK ergonomics (typed clients, sensible defaults, retries with backoff).

### 2. Data, Storage & Consistency
- **Schema & Migrations:** Primary entities, indexing/query patterns, zero-downtime migration strategy, and data retention/archival rules.
- **Async & Event-Driven Flows:** Queues, background workers, webhook delivery + signature verification + retry/dead-letter policies, and eventual-consistency boundaries.

### 3. Security, Auth & Multi-Tenancy
- **AuthN / AuthZ Boundaries:** API keys, OAuth/JWT, scoped permissions (RBAC/ABAC), tenant isolation, and secret rotation.
- **Abuse & Compliance:** Rate limiting / quotas, input/payload size validation, audit logging, and PII/encryption at rest and in transit.

### 4. Reliability, SLAs & Observability
- **Targets & Resilience:** Latency (p50/p95/p99) and availability budgets, timeouts, circuit breakers, and graceful degradation.
- **Telemetry:** Health/readiness checks, structured logs with correlation/trace IDs, metrics, and actionable alerting thresholds.
