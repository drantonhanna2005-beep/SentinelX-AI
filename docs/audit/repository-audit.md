# Deliverable 1: Repository Audit

**Repository:** `https://github.com/magic-mina1/SentinelX-AI.git`  
**Audit Date:** 2026-12-01  
**Audit Scope:** Phase 1 — Initial Repository Inspection & Readiness Assessment

---

## 1. Existing Structure

Upon cloning `https://github.com/magic-mina1/SentinelX-AI.git`, the repository was **completely empty** (unborn `main` branch, 0 commits, 0 tracked files, no `.gitignore`, no `README.md`, no CI/CD workflows).

```text
SentinelX-AI/ (initial clone state)
└── .git/ (no commits yet)
```

---

## 2. Existing Technologies

None present in the repository at the time of audit. The target technology stack is defined in the engineering specification:

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Lucide, TanStack Query, React Flow, Recharts, Vitest
- **Backend:** Python, FastAPI, Pydantic v2, SQLAlchemy 2.x, Alembic, Pytest
- **Database:** Neon PostgreSQL
- **Multi-Agent AI:** LangGraph + Cloud LLM API with provider abstraction
- **Security Monitoring:** Wazuh Manager + Custom Integration Bridge
- **Automation:** n8n Cloud
- **Infrastructure & CI/CD:** Docker, Docker Compose, GitHub Actions, Vercel (Web), Render (API)

---

## 3. Reusable Components

- **None** in the existing repository (greenfield initialization).
- **External / Specification Assets:** All domain contracts, table definitions, API routes, agent roles, and n8n workflow topologies are cleanly specified and can be directly codified into `contracts/`, `database/`, `apps/`, `ai/`, and `automation/`.

---

## 4. Missing Components (100% Greenfield Gap)

Every functional layer must be scaffolded from scratch in Phase 2–3:

| Layer | Missing Components |
|---|---|
| **Repository Root** | `.gitignore`, `.env.example`, `README.md`, `CONTRIBUTING.md`, branch protection (`main` / `develop`) |
| **Backend (`apps/api`)** | FastAPI app skeleton, config/settings, JWT + RBAC auth, Wazuh ingestion endpoint, event deduplication, deterministic correlation engine, investigation orchestration trigger, approval API, SSE streaming, Alembic migrations, Pytest suite |
| **Frontend (`apps/web`)** | Vite + React + TS scaffold, Tailwind dark SOC theme, TanStack Query client, Auth flow, 11 SOC pages (Overview, Live Events, Incidents, Investigation Room, Timeline, Attack Graph, MITRE Mapping, Response Center, Automation Center, Reports), Vitest suite |
| **AI System (`ai/`)** | Typed `InvestigationState`, LangGraph workflow, 5 specialized agents, prompt-injection hardened prompt templates, Pydantic structured output schemas, deterministic risk-scoring validator, AI test suite |
| **Wazuh Bridge (`apps/wazuh-bridge`)** | `custom-sentinelx.py` integration script, `config.example.xml`, sanitized JSON alert fixtures, bounded retry & dedup logic |
| **Automation (`automation/`)** | Exportable JSON for Workflow A (Triage), Workflow B (Human Approval), Workflow C (Incident Lifecycle) |
| **Contracts (`contracts/`)** | JSON Schemas for `event`, `incident`, `investigation`, `response` |
| **Database (`database/`)** | PostgreSQL DDL (`schema.sql`), development seed (`seed.sql`) |
| **Infra & CI (`infra/`, `.github/`)** | `docker-compose.yml`, `Dockerfile.api`, `Dockerfile.web`, GitHub Actions CI workflows |

---

## 5. Architecture Decisions (ADRs)

| ID | Decision | Rationale |
|---|---|---|
| **ADR-01** | **Monorepo with separated `apps/` and `ai/` packages** | Keeps FastAPI, React, Wazuh bridge, and LangGraph cleanly decoupled while sharing `contracts/` and `database/` schemas across the 6 engineering teams. |
| **ADR-02** | **Backend as authoritative control plane** | FastAPI owns authentication, RBAC, deterministic correlation, deterministic risk-score validation, persistence, and response approvals. LLMs never execute actions or mutate state directly. |
| **ADR-03** | **Deterministic Correlation + AI Reasoning split** | Python rules group related events reliably and reproducibly; LangGraph agents interpret context, generate hypotheses, and map MITRE ATT&CK with mandatory `evidence_id` citations. |
| **ADR-04** | **Human-in-the-Loop (HITL) Gate for all responses** | `ResponseAdvisor` only proposes actions. Execution requires an authenticated analyst/admin approval via `POST /incidents/{incident_id}/approvals` before n8n is triggered. |
| **ADR-05** | **Server-Sent Events (SSE) for investigation progress** | `GET /investigations/{investigation_id}/stream` provides lightweight, HTTP-native real-time node progress to the Investigation Room without WebSocket state overhead. |
| **ADR-06** | **Branching discipline (`develop` integration branch)** | Because `main` is protected from direct commits, Phase 1 documentation is initialized on `develop` and promoted to `main` via PR review. |

---

## 6. Integration Dependencies

1. **Wazuh Manager → FastAPI:** Outbound HTTPS `POST /api/v1/integrations/wazuh/alerts` authenticated via `X-API-Key` / Bearer token. Sanitized fixtures allow full offline/CI testing without a live Wazuh VM.
2. **FastAPI → Neon PostgreSQL:** Async SQLAlchemy 2.x (`asyncpg`) with `sslmode=require` and bounded connection pooling.
3. **FastAPI / LangGraph → Cloud LLM API:** Provider-abstracted client with strict timeouts (`30s`), bounded retries (`2`), and Pydantic structured output parsing.
4. **FastAPI ↔ n8n Cloud:** Outbound authenticated webhooks from FastAPI to n8n; inbound authenticated callback webhooks from n8n to FastAPI for approval/lifecycle sync.
5. **Vercel (Web) → Render (API):** HTTPS REST + SSE with strict CORS allowlist.

---

## 7. Security Considerations (Audit Summary)

- **Untrusted Log Ingestion:** Wazuh alerts can contain attacker-controlled strings (usernames, HTTP User-Agents, URLs, filenames). All log fields must be treated as untrusted data and isolated from LLM system instructions.
- **No Public Wazuh Exposure:** Wazuh Manager communicates *outbound* only; its management API is never exposed publicly.
- **Secret Isolation:** `.env` files, Neon connection strings, LLM keys, and n8n webhook secrets remain strictly on the backend/platform secret stores.
- **Idempotency & Replay Defense:** Event ingestion uses unique event identifiers (`external_event_id` / `source + wazuh_alert_id`) to prevent duplicate records; n8n webhooks use idempotency keys and HMAC/token verification.

---

## 8. Delivery Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| **7-day timeline compression across 6 teams** | High | High | Freeze Phase 1 contracts early; use `contracts/*.json` and sanitized Wazuh fixtures so Frontend, AI, and n8n teams work in parallel from Day 2. |
| **LLM structured output failures / timeouts** | Medium | Medium | Enforce Pydantic v2 validation, bounded retries, deterministic fallback risk scoring, and node-level error recovery in LangGraph. |
| **Live Wazuh / n8n Cloud unavailability during dev** | Medium | Medium | Provide sanitized Wazuh JSON fixtures and local mock webhook receivers in `apps/api/tests/` and `infra/docker-compose.yml`. |
| **Cross-team merge conflicts on shared models** | Medium | Medium | Strict ownership boundaries (Team Beta owns `models/` and `migrations/`; Team Alpha owns `ai/`). |
| **Prompt injection via crafted security logs** | High | Medium | Delimit untrusted log payloads, strip/escape control directives, validate all agent outputs against known `evidence_id`s in PostgreSQL. |
