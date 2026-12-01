# Deliverable 2 & 3: System Architecture Specification & Monorepo Structure

## 1. System Architecture Overview

SentinelX AI is structured around three decoupled pipelines coordinated by the **FastAPI Backend**, which serves as the single authoritative layer for authentication, authorization, persistence, deterministic logic, and response governance.

### 1.1 Security Event Pipeline
1. **Wazuh Manager** detects host/network activity and writes JSON alerts.
2. **Custom Integration Bridge (`apps/wazuh-bridge`)** reads alert JSON, normalizes core metadata, preserves raw payloads, and posts over HTTPS with bounded retries.
3. **FastAPI Ingestion API (`apps/api`)** authenticates the bridge, validates payloads with Pydantic v2, and deduplicates using unique alert identifiers.
4. **Deterministic Correlation Engine** evaluates incoming normalized events against deterministic Python rules (time window, shared source IP, agent ID, rule group, user) to group related events into **Incidents**.
5. **Neon PostgreSQL** persists raw/normalized events, incidents, and `incident_events` mappings.

### 1.2 AI Investigation Pipeline
1. An analyst (or automated triage rule) triggers `POST /api/v1/incidents/{incident_id}/investigate`.
2. **LangGraph Orchestrator (`ai/orchestrator.py`, `ai/graph.py`)** initializes a typed `InvestigationState` and creates an `investigations` record.
3. Five specialized agents execute sequentially with deterministic checkpoints:
   - **Log Analyst:** Classifies normalized events, flags anomalies, notes missing telemetry.
   - **Correlation Agent:** Explains deterministic correlation clusters and event relationships.
   - **Threat Hunter:** Forms attack hypotheses and maps supporting `evidence_id`s to MITRE ATT&CK tactics/techniques.
   - **Incident Analyst:** Synthesizes summary, severity factors, and limitations; **backend deterministic logic** computes/validates the final risk score.
   - **Evidence Sufficiency Check:** Conditional gate ensuring conclusions reference valid `evidence_id`s (or marks uncertainty/missing evidence).
   - **Response Advisor:** Proposes prioritized, non-destructive defensive actions requiring human approval.
4. Every node execution is recorded in `agent_runs` and streamed to the UI via SSE.

### 1.3 Human-Approved Response Pipeline
1. Analyst reviews the investigation in the **Investigation Room** (`apps/web`).
2. Analyst submits `POST /api/v1/incidents/{incident_id}/approvals` (Approve / Reject).
3. FastAPI verifies RBAC permissions (`analyst` / `admin`), records the decision in `response_actions` and `audit_logs`, and triggers **n8n** via authenticated webhook.
4. **n8n Cloud** executes the approved workflow (GitHub Issue / ticket creation, SOC team notification) and reports execution status back to `automation_runs`.

---

## 2. Monorepo Structure

The repository adopts the following monorepo layout, separating deployable applications, AI orchestration, automation definitions, shared contracts, database artifacts, and documentation:

```text
sentinelx-ai/
│
├── apps/
│   ├── api/                        # FastAPI Backend (Team Beta)
│   │   ├── app/
│   │   │   ├── core/               # Config, security, logging, DB session
│   │   │   ├── api/v1/             # Route handlers (thin controllers)
│   │   │   ├── models/             # SQLAlchemy 2.x ORM models
│   │   │   ├── schemas/            # Pydantic v2 request/response schemas
│   │   │   ├── repositories/       # Data access layer
│   │   │   ├── services/           # Business logic, correlation, risk scoring
│   │   │   ├── integrations/       # Wazuh parser, n8n client, LLM adapter
│   │   │   └── workers/            # Async investigation runner
│   │   ├── tests/                  # Pytest unit & integration tests
│   │   ├── alembic/                # Database migrations
│   │   └── requirements.txt
│   │
│   ├── web/                        # React + TypeScript Frontend (Team Gamma)
│   │   ├── src/
│   │   │   ├── app/                # Router, providers, layout shell
│   │   │   ├── components/         # Reusable dark SOC UI primitives
│   │   │   ├── features/           # Domain pages (Investigation Room, etc.)
│   │   │   ├── hooks/              # TanStack Query & SSE hooks
│   │   │   ├── services/           # Typed API client
│   │   │   └── types/              # TypeScript interfaces aligned to contracts/
│   │   └── package.json
│   │
│   └── wazuh-bridge/               # Wazuh Custom Integration (Team Zeta / Beta)
│       ├── custom-sentinelx.py
│       ├── config.example.xml
│       ├── fixtures/               # Sanitized Wazuh alert JSON fixtures
│       └── README.md
│
├── ai/                             # LangGraph Multi-Agent System (Team Alpha)
│   ├── orchestrator.py             # Entrypoint, timeouts, persistence hooks
│   ├── graph.py                    # LangGraph StateGraph definition
│   ├── state.py                    # TypedDict / Pydantic InvestigationState
│   ├── agents/                     # 5 specialized agent modules
│   ├── schemas/                    # Structured output Pydantic models
│   ├── prompts/                    # Prompt-injection hardened templates
│   └── tests/                      # AI unit, resilience & injection tests
│
├── automation/                     # n8n Workflows (Team Delta)
│   ├── workflows/
│   │   ├── workflow_a_triage.json
│   │   ├── workflow_b_approval.json
│   │   └── workflow_c_lifecycle.json
│   └── README.md
│
├── contracts/                      # Cross-team JSON Schemas (Shared)
│   ├── event.schema.json
│   ├── incident.schema.json
│   ├── investigation.schema.json
│   └── response.schema.json
│
├── database/                       # SQL DDL & Seed Data (Team Beta)
│   ├── schema.sql
│   └── seed.sql
│
├── docs/                           # Architecture, Specs & Runbooks (All / Zeta)
│   ├── audit/
│   ├── architecture/
│   ├── api/
│   ├── agents/
│   ├── database/
│   ├── deployment/
│   └── security/
│
├── infra/                          # Containers & Local Stack (Team Epsilon)
│   ├── docker-compose.yml
│   ├── Dockerfile.api
│   └── Dockerfile.web
│
├── .github/
│   └── workflows/                  # CI/CD pipelines (Team Epsilon)
│
├── .env.example
├── .gitignore
├── README.md
└── CONTRIBUTING.md
```

---

## 3. Architectural Boundaries & Invariants

1. **No Business Logic in Routes:** `apps/api/app/api/v1/` only handles HTTP parsing, auth dependencies, and calling `services/`.
2. **Backend-Validated Risk Scoring:** AI agents propose severity factors, but `services/risk_scoring.py` deterministically computes/validates the numeric risk score (`0–100`) and severity tier.
3. **Evidence Grounding:** Every `attack_techniques` mapping and `investigation` conclusion must reference existing `evidence.id` UUIDs.
4. **No Autonomous Destructive Actions:** Neither LangGraph agents nor n8n workflows may execute host isolation, firewall drops, or shell commands without explicit human approval recorded in `response_actions` and `audit_logs`.
