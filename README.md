# SentinelX AI

**AI-Powered Security Operations Center (SOC) Investigation & Incident Response Platform**

SentinelX AI integrates with **Wazuh** to ingest security alerts, correlates related events deterministically, and orchestrates a **LangGraph** multi-agent system to investigate suspicious activity. It produces evidence-backed incident reports, maps techniques to **MITRE ATT&CK**, and executes human-approved response workflows via **n8n**.

> **Current Phase:** Phase 1 — Repository Audit & Architecture Design  
> **Status:** Architecture and contract specifications ready for review prior to Phase 2 implementation.

## Core Architecture

- **Frontend (`apps/web`):** React, TypeScript, Vite, Tailwind CSS, TanStack Query, React Flow, Recharts
- **Backend (`apps/api`):** Python, FastAPI, Pydantic v2, SQLAlchemy 2.x, Alembic
- **Database (`database`):** Neon PostgreSQL (UUID PKs, UTC timestamps, JSONB)
- **Multi-Agent AI (`ai`):** LangGraph orchestrator with 5 specialized agents (Log Analyst, Correlation Agent, Threat Hunter, Incident Analyst, Response Advisor)
- **SIEM Bridge (`apps/wazuh-bridge`):** Custom Wazuh integration script with bounded retries and deduplication
- **Automation (`automation`):** n8n Cloud workflows for triage, human-approved response, and incident lifecycle

## Phase 1 Deliverables

| # | Deliverable | Location |
|---|---|---|
| 1 | Repository Audit | [docs/audit/repository-audit.md](docs/audit/repository-audit.md) |
| 2 | System Architecture Specification | [docs/architecture/system-architecture.md](docs/architecture/system-architecture.md) |
| 3 | Monorepo Structure | [docs/architecture/system-architecture.md#monorepo-structure](docs/architecture/system-architecture.md#monorepo-structure) |
| 4 | Architecture Diagrams | [docs/architecture/diagrams.md](docs/architecture/diagrams.md) |
| 5 | Database ERD & Schema | [docs/database/erd-and-schema.md](docs/database/erd-and-schema.md) & [database/schema.sql](database/schema.sql) |
| 6 | API Contract Specification | [docs/api/api-contracts.md](docs/api/api-contracts.md) |
| 7 | Multi-Agent Contract Specification | [docs/agents/multi-agent-contracts.md](docs/agents/multi-agent-contracts.md) |
| 8 | Wazuh Integration Design | [docs/architecture/wazuh-integration.md](docs/architecture/wazuh-integration.md) |
| 9 | n8n Workflow Specifications | [docs/architecture/n8n-workflows.md](docs/architecture/n8n-workflows.md) |
| 10 | Team Ownership Matrix | [docs/architecture/team-ownership-roadmap.md](docs/architecture/team-ownership-roadmap.md) |
| 11 | Seven-Day Delivery Roadmap | [docs/architecture/team-ownership-roadmap.md#seven-day-delivery-roadmap](docs/architecture/team-ownership-roadmap.md#seven-day-delivery-roadmap) |
| 12 | Security & Deployment Considerations | [docs/security/security-considerations.md](docs/security/security-considerations.md) & [docs/deployment/deployment-architecture.md](docs/deployment/deployment-architecture.md) |

## Git Workflow

- `main` — protected production branch (no direct commits)
- `develop` — integration branch
- `feature/*` — scoped feature branches off `develop`

See [CONTRIBUTING.md](CONTRIBUTING.md) for engineering standards and PR guidelines.
