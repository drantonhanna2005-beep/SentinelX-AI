# Deliverable 12A: Security Considerations

## 1. Threat Model & Trust Boundaries

1. **Wazuh Alerts (Untrusted External Input):** Attackers can craft payloads in SSH usernames, HTTP headers, filenames, or command lines that end up in Wazuh alerts.
2. **LLM Reasoning Layer:** Must never be trusted to enforce authorization, compute authoritative risk scores, or execute actions directly.
3. **Human-in-the-Loop Gate:** All response actions require an authenticated `analyst` or `admin` approval.

---

## 2. Required Security Controls

| Control Area | Implementation Requirement |
|---|---|
| **Authentication & RBAC** | `bcrypt`/`argon2` password hashing; short-lived JWTs; role enforcement (`admin`, `analyst`, `viewer`) on every route (`viewer` is strictly read-only). |
| **Wazuh Bridge Auth** | Dedicated `X-Wazuh-API-Key` secret; HTTPS-only outbound transport; Wazuh management API never exposed publicly. |
| **Webhook Security (n8n)** | HMAC-SHA256 signature verification (`X-N8N-Signature`) + `idempotency_key` enforcement on `automation_runs`. |
| **LLM Prompt-Injection Defense** | Strict `<untrusted_telemetry>` data delimiting; system prompt hardening; post-output Pydantic validation verifying all `evidence_id`s belong to the active investigation. |
| **CORS & Rate Limiting** | Strict `CORS_ORIGINS` allowlist (no wildcard `*` with credentials); rate limiting on `/auth/login` and `/integrations/wazuh/alerts`. |
| **Secret Management** | `.env` excluded via `.gitignore`; all secrets stored in Render, Vercel, Neon, and GitHub Actions secret managers. |
| **Audit Logging** | Immutable `audit_logs` records for login, investigation trigger, incident closure, and every response approval/rejection. |
| **Error Handling** | Never leak stack traces, SQL queries, or internal IPs in API responses; log structured details server-side with `request_id`. |
