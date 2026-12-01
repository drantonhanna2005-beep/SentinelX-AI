# Deliverable 9: n8n Workflow Specifications

**Location:** `automation/workflows/`  
**Target Platform:** n8n Cloud  
**Security:** All webhooks require `X-N8N-Signature` / Bearer secret verification, payload schema validation, and an `idempotency_key` recorded in `automation_runs`.

---

## 1. Workflow A — Incident Triage (`workflow_a_triage.json`)

- **Trigger:** Outbound webhook from FastAPI when a new `high` or `critical` incident is created.
- **Flow:**
  1. `Webhook` → Validate signature & required fields (`incident_id`, `severity`, `idempotency_key`).
  2. `HTTP Request` → `GET /api/v1/incidents/{incident_id}` (verify authoritative state).
  3. `IF` (`severity` in `["high", "critical"]`) → Create GitHub Issue with incident summary & link.
  4. `Notify SOC Team` (Slack/Email/Discord configurable node).
  5. `HTTP Request` → Callback to FastAPI updating `automation_runs` status (`succeeded` / `failed`).

---

## 2. Workflow B — Human Approval (`workflow_b_approval.json`)

- **Trigger:** Outbound webhook from FastAPI after `POST /api/v1/incidents/{incident_id}/approvals` records an `approved` decision.
- **Flow:**
  1. `Approval Webhook` → Authenticate signature & `idempotency_key`.
  2. `Validate Decision` → Confirm `decision == "approved"` and `approved_by` is present.
  3. `HTTP Request` → `GET /api/v1/incidents/{incident_id}` to confirm backend approval state.
  4. `Create Response Ticket` (GitHub Issue / Jira-compatible ticket with approved action plan).
  5. `Notify SOC Team` with ticket reference.
  6. `Save Audit Information` → Callback to FastAPI `automation_runs` with `external_reference`.
- **Safety Constraint:** No unrestricted shell execution or autonomous destructive host/firewall commands.

---

## 3. Workflow C — Incident Lifecycle (`workflow_c_lifecycle.json`)

- **Trigger:** Outbound webhook from FastAPI when incident status transitions (`contained`, `closed`).
- **Flow:**
  1. `Status Change Webhook` → Authenticate & validate payload.
  2. `Fetch Incident` → `GET /api/v1/incidents/{incident_id}`.
  3. `Update GitHub Issue` → Add resolution comment and close issue if `status == "closed"`.
  4. `Notify Team` → Post lifecycle update.
  5. `Record Execution Result` → Update `automation_runs`.
