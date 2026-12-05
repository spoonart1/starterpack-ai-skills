---
name: system-architecture-adr
description: System architecture design, Architecture Decision Records (ADRs), C4 diagrams, REST/GraphQL/webhook API contract design, SLA/latency budgeting, and multi-agent Work Breakdown Structure (WBS) orchestration.
metadata:
  version: "1.0.0"
  domain: "architecture"
---

# System Architecture, API Contracts & Orchestration

Architecture specification and task-orchestration playbook for turning validated PRDs into unambiguous system boundaries, Architecture Decision Records (ADRs), locked API contracts, and disjoint multi-agent work slices. Pair with `supabase` and `supabase-postgres-best-practices` for database/RLS contracts and `ponytail` to resist over-engineering.

## 1. Architecture Modeling (C4 & Boundaries)

Model the system at the lowest diagram depth needed for shared clarity before implementation starts:

- **Context View:** System under design, external user personas, and third-party services (auth, payments, email, storage, webhooks).
- **Container View:** Deployable units (Web app, Mobile app, API/Edge Functions, Postgres/Storage, background workers/queues) with explicit transport protocols and auth mechanisms.
- **Component & Sequence Views (for non-trivial flows):** Request path, trust boundaries, synchronous vs asynchronous boundaries, and failure/rollback paths.
- **Diagram Rules:** Use Mermaid `flowchart`, `sequenceDiagram`, or `erDiagram` with double-quoted node labels whenever labels contain parentheses, brackets, or slashes (e.g., `api["API Gateway (REST /v1)"]`). Keep data ownership explicit: state which service or table is the single source of truth for each entity.

## 2. Architecture Decision Records (ADR Template)

Create a numbered ADR (`docs/adr/ADR-NNN-<slug>.md` or inline spec section) whenever a decision changes data ownership, auth trust boundaries, sync vs async execution, third-party vendor lock-in, or migration reversibility. Keep each ADR concise:

```markdown
# ADR-NNN: <Decision Title>
- **Status:** Proposed | Accepted | Superseded by ADR-XXX
- **Context & Constraints:** <Requirements, scale targets, hard limits driving the choice>
- **Decision:** <Exact chosen design and component/schema impact>
- **Alternatives Considered:**
  1. <Option A> - <Pros, cons, why rejected>
  2. <Option B> - <Pros, cons, why rejected>
- **Consequences & Rollback Cost:** <Operational trade-offs, migration risks, how to revert>
- **Verification Criteria:** <Observable test, benchmark, or contract check proving it works>
```

## 3. API & Integration Contract Standards

Lock backend and client contracts before `frontend-engineer` or `mobile-engineer` begins parallel UI work:

- **Versioning & Endpoints:** Prefix public HTTP APIs (`/v1/...`) and preserve additive-only backwards compatibility within a version (never break or silently rename live response fields).
- **Deterministic Error Envelope:** Standardize error responses across all endpoints and Edge Functions:
  ```json
  { "error": { "code": "RESOURCE_CONFLICT", "message": "Human-readable explanation", "details": {}, "request_id": "req_..." } }
  ```
- **Pagination & Bounded `GET` Filters:** Require cursor or limit/offset pagination with a capped `limit` (e.g., default `20`, max `100`) on every collection endpoint. Never pass unbounded arrays (`> 20` UUIDs/IDs) in `GET` query strings or PostgREST `.in(...)` / `.or(...)` URL filters; use selective predicates, date ranges, or a `POST` RPC instead.
- **Idempotency, Concurrency & Rate Limits:** Require `Idempotency-Key` headers or unique natural keys on payment, order, and retryable mutations. Protect concurrent state transitions with optimistic concurrency (`version` / `updated_at` check or atomic SQL `CASE`/`UPDATE ... WHERE`) returning `409 Conflict`. Document `429 Too Many Requests` limits with `Retry-After`.
- **External Webhooks & Background Jobs:** Verify webhook HMAC signatures against raw payload bytes, enforce timestamp replay windows, deduplicate by external `event_id` in durable storage, set explicit upstream timeouts, and define retry + dead-letter recovery paths.

## 4. Non-Functional Budgets & Observability

Define concrete measurable targets matched to product scope (never invent unvalidated enterprise complexity):

- **Latency & Availability Budgets:** State expected p50/p95/p99 latency per critical path (e.g., UI read, write mutation, background job SLA) and target availability / RPO / RTO where data loss matters.
- **Payload & Query Guardrails:** Enforce maximum request body sizes, attachment size/MIME limits, and DB query timeouts. Avoid N+1 round trips across service or client boundaries.
- **Structured Observability & Healthchecks:** Propagate a correlation `request_id` across client, API, Edge Functions, and worker logs. Never log secrets, session tokens, passwords, or full sensitive PII. Require a real dependency healthcheck and a rollback backup/verification step for deployment scripts.

## 5. Multi-Agent WBS & Orchestration Protocol

Decompose implementation into dependency-ordered slices with **disjoint file ownership** so parallel agents never overwrite each other:

| Slice ID | Owner Agent | Depends On | Owned Paths / Modules | Locked Contracts | Exit Verification |
|---|---|---|---|---|---|
| `S1` | `lead-software-architect` | PRD | `supabase/migrations/`, `docs/adr/` | Schema, RLS, API spec | Migration + RLS test pass |
| `S2` | `frontend-engineer` | `S1` | `apps/web/**` | `/v1/*` JSON + Types | Build + Delivery Gate |
| `S3` | `mobile-engineer` | `S1` | `apps/mobile/**` | `/v1/*` JSON + Deep links | Typecheck + Unit tests |

- **Standard Squad Sequence:**
  1. **Contract Lock (`product-manager` -> `lead-software-architect`):** Finalize schema, RLS policies (`(select auth.uid())`), API error envelopes, and state transitions. Run pre-code threat review with `security-engineer` on high-risk boundaries.
  2. **Parallel Build (`frontend-engineer` + `mobile-engineer`):** Dispatch independent slices only after `S1` contracts are locked.
  3. **Review & Verification Gate (`code-reviewer`, `qa-engineer`, `security-engineer`):** Route diffs to read-only review, QA acceptance/regression checks, and RLS/trust-boundary audits.
  4. **Architect Release Sign-Off:** Verify zero unresolved contract mismatches, passing verification evidence, and synced docs before completion.

## 6. Architecture Sign-Off Checklist

Before assigning implementation slices:

- [ ] Every external dependency, trust boundary, and single source of truth is named.
- [ ] All significant structural or irreversible trade-offs have a recorded `ADR-NNN`.
- [ ] Request/response schemas, error codes, idempotency, pagination caps, and auth/RLS contracts are locked.
- [ ] Each engineering slice specifies disjoint file ownership and an objective exit check.
- [ ] Simplicity check (`ponytail`): no speculative microservices, queues, caches, or abstractions added without concrete load or correctness justification.
