# Deliverable 12B: Deployment Architecture

## 1. Target Platform Matrix

| Component | Platform | Notes |
|---|---|---|
| **Frontend (`apps/web`)** | **Vercel** | Static/SPA build (`vite build`), `VITE_API_BASE_URL` env var pointing to Render API. |
| **Backend (`apps/api` + `ai/`)** | **Render** | Dockerized FastAPI service (`infra/Dockerfile.api`), health check on `GET /api/v1/health`. |
| **Database** | **Neon PostgreSQL** | Managed PostgreSQL 16+ with connection pooler (`sslmode=require`). |
| **Automation** | **n8n Cloud** | Hosts Workflows A, B, C with encrypted credentials for GitHub & SOC notifications. |
| **Security Monitoring** | **Secured Wazuh VM** | Runs `custom-sentinelx.py` outbound over HTTPS to Render API. |
| **Source Control & CI/CD** | **GitHub + GitHub Actions** | Automated `pytest`, `vitest`, Docker build checks, and contract validation on PRs to `develop` and `main`. |

---

## 2. Local Development & Containerization

- `infra/docker-compose.yml` orchestrates local PostgreSQL, FastAPI (`apps/api`), and Vite (`apps/web`) for offline/local development without requiring cloud credentials.
- Alembic migrations (`alembic upgrade head`) run as a controlled pre-deploy/release step against Neon PostgreSQL.

## 3. Operational Readiness Checklist

- [ ] `GET /api/v1/health` verifies database connectivity.
- [ ] Structured JSON logging enabled across `apps/api` and `ai/`.
- [ ] All secrets configured via platform environment variables (zero secrets in Git).
- [ ] Branch protection enabled on `main` (PR + CI required).
