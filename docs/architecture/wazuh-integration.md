# Deliverable 8: Wazuh Integration Design

**Component:** `apps/wazuh-bridge/`  
**Files:** `custom-sentinelx.py`, `config.example.xml`, `fixtures/*.json`, `README.md`

---

## 1. Integration Architecture

- **Communication Direction:** Strictly **outbound** from the secured Wazuh VM to FastAPI (`POST /api/v1/integrations/wazuh/alerts`) over HTTPS.
- **Wazuh Management API:** Never exposed publicly.
- **Authentication:** `X-Wazuh-API-Key` header validated by FastAPI against `WAZUH_INGEST_API_KEY`.

---

## 2. Bridge Responsibilities (`custom-sentinelx.py`)

1. **Read Alert JSON:** Reads the Wazuh alert file path passed by `wazuh-integrator` (`sys.argv[1]`).
2. **Extract Core Fields:**
   - `external_event_id`: `<wazuh_alert_id>` (fallback: deterministic SHA-256 of `timestamp + agent.id + rule.id + full_log`)
   - `occurred_at`: ISO-8601 UTC timestamp
   - `rule`: `id`, `level`, `description`, `groups`, `mitre`
   - `agent`: `id`, `name`, `ip`
   - `network/auth`: `srcip`, `dstip`, `srcport`, `dstport`, `srcuser`, `dstuser`
3. **Preserve Original Payload:** Attaches full original JSON under `raw_payload` for forensic auditability.
4. **Bounded Retry & Timeout:**
   - Connect/Read timeout: `5s` / `10s`
   - Max retries: `3` with exponential backoff (`1s`, `2s`, `4s`) on `429`, `502`, `503`, `504`, or network timeouts.
   - Fails fast on `400`/`401`/`403` and logs structured error locally.
5. **Deduplication:** FastAPI enforces `UNIQUE(external_event_id)` on `security_events` so retried deliveries are idempotent (`200 OK`, `deduplicated: true`).

---

## 3. Offline & CI Testing

`apps/wazuh-bridge/fixtures/` will provide sanitized JSON alert fixtures covering:
- SSH brute-force sequence (multiple failed auths + success)
- Suspicious `sudo` / privilege escalation
- Outbound C2 / anomalous process execution
- Malformed / prompt-injection-laden alert payload (for security testing)
