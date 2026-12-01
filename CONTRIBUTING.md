# Contributing to SentinelX AI

## Branching Model

```text
main
└── develop
    ├── feature/wazuh-ingestion
    ├── feature/database-schema
    ├── feature/auth-rbac
    ├── feature/langgraph-orchestrator
    ├── feature/soc-dashboard
    ├── feature/investigation-ui
    ├── feature/n8n-triage
    └── feature/deployment-ci
```

- **No direct commits to `main`.** All changes flow from `feature/*` → `develop` → `main` via reviewed Pull Requests.
- Keep PRs small, focused, and linked to a single team responsibility.

## Engineering Standards

1. **Modularity:** Keep business logic in `services/`, data access in `repositories/`, and HTTP handling in `api/v1/`.
2. **Type Safety:** Use Python type hints + Pydantic v2 on the backend, and strict TypeScript on the frontend.
3. **Migrations:** All schema changes must go through Alembic migrations.
4. **Security:** Never commit `.env` files, API keys, or connection strings. Treat all external logs and LLM outputs as untrusted data.
5. **Testing:** Every PR must include unit/integration tests and pass CI checks (`pytest`, `vitest`, linting).
