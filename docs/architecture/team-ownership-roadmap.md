# Deliverable 10 & 11: Team Ownership Matrix & Seven-Day Delivery Roadmap

## 1. Team Ownership Matrix

| Team | Members | Primary Ownership | Repository Paths | Feature Branches |
|---|---|---|---|---|
| **Alpha** | Mina Amjad, Anton Hanna, Armia Ayman | AI & Multi-Agent System (LangGraph, agent contracts, orchestrator, prompt-injection defenses) | `ai/`, `docs/agents/` | `feature/langgraph-orchestrator` |
| **Beta** | Abdullah Hammad, Mahmoud Ali, Mahrous Osama | Backend & Database (FastAPI, SQLAlchemy, Alembic, Auth/RBAC, correlation, risk scoring) | `apps/api/`, `database/`, `contracts/` | `feature/database-schema`, `feature/auth-rbac`, `feature/wazuh-ingestion` |
| **Gamma** | Omar El-Basty, Abdelrahman Mahmoud | Frontend (React, TypeScript, Vite, 11 SOC pages, React Flow, Recharts, SSE UI) | `apps/web/` | `feature/soc-dashboard`, `feature/investigation-ui` |
| **Delta** | Ayman Kamil, Karim El-Saeed | n8n Automation (Workflows A, B, C, webhook security, idempotency, ticket/alert nodes) | `automation/` | `feature/n8n-triage` |
| **Epsilon** | Victoria, Damiana Gaber | DevOps & QA (Docker, Compose, GitHub Actions CI/CD, E2E & integration testing) | `infra/`, `.github/`, integration suites | `feature/deployment-ci` |
| **Zeta** | Amira Essam, Sarah Hamada | Cybersecurity Research & Docs (Wazuh bridge/fixtures, MITRE mapping validation, security docs) | `apps/wazuh-bridge/`, `docs/` | `feature/wazuh-ingestion` (with Beta) |

---

## 2. Seven-Day Delivery Roadmap

| Day | Milestone | Key Deliverables & Exit Criteria |
|---|---|---|
| **Day 1** | **Foundation** | Phase 1 architecture review complete; monorepo scaffolded; `contracts/*.json`, `database/schema.sql`, Alembic init, FastAPI & Vite skeletons, Docker Compose running locally. |
| **Day 2** | **Core Development** | JWT Auth + RBAC (`admin`, `analyst`, `viewer`), Wazuh bridge + `POST /integrations/wazuh/alerts` with deduplication, sanitized fixtures, frontend layout shell & auth page, Log Analyst agent prototype. |
| **Day 3** | **AI Integration** | Deterministic correlation engine (`incident_events`), deterministic risk scoring, full 5-agent LangGraph orchestrator with SSE streaming (`/investigations/{id}/stream`) and Pydantic output validation. |
| **Day 4** | **Investigation UI** | SOC Overview, Live Events, Incident Center, Investigation Room (timeline, evidence panel, MITRE ATT&CK mapping, React Flow attack graph, Recharts analytics, approval controls). |
| **Day 5** | **Automation** | n8n Workflows A (Triage), B (Human Approval), C (Lifecycle) exported & wired to FastAPI `POST /incidents/{id}/approvals` and `automation_runs` audit logging. |
| **Day 6** | **Integration & QA** | Full E2E pipeline test (Wazuh fixture → FastAPI → Neon → Correlation → LangGraph → Investigation Room → Human Approval → n8n → Audit), prompt-injection tests, security & RBAC checks. |
| **Day 7** | **Release Preparation** | Feature freeze, defect triage & fixes, deployment to Vercel + Render + Neon + n8n Cloud, final runbooks & live demo rehearsal. |
