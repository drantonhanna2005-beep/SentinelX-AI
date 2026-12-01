# Deliverable 4: Architecture Diagrams

## 1. End-to-End Platform & Deployment Topology

```mermaid
flowchart LR
    subgraph WazuhVM["Secured Wazuh VM"]
        WM["Wazuh Manager"] --> WB["Custom Integration Bridge"]
    end

    subgraph Cloud["Cloud Platform"]
        WEB["Frontend (Vercel: React + Vite)"]
        API["Backend API (Render: FastAPI)"]
        AI["LangGraph Multi-Agent Orchestrator"]
        DB["Neon PostgreSQL (Pooler + SSL)"]
        LLM["Cloud LLM API (Provider Abstraction)"]
        N8N["n8n Cloud Workflows"]
        GH["GitHub Issues / SOC Notifications"]
    end

    WB -->|"HTTPS POST /integrations/wazuh/alerts"| API
    WEB <-->|"HTTPS REST + SSE (/api/v1)"| API
    API <-->|"Async SQLAlchemy"| DB
    API -->|"Trigger Investigation"| AI
    AI <-->|"Structured Outputs"| LLM
    AI -->|"Persist Agent Runs & Evidence"| DB
    API -->|"Signed Webhook"| N8N
    N8N -->|"Create/Update Tickets & Notify"| GH
    N8N -->|"Authenticated Status Callback"| API
```

---

## 2. Security Event Ingestion & Correlation Pipeline

```mermaid
sequenceDiagram
    participant W as Wazuh Bridge
    participant API as FastAPI Ingestion API
    participant VAL as Pydantic Validator & Dedup
    participant COR as Deterministic Correlation Engine
    participant DB as Neon PostgreSQL
    participant N8N as n8n Triage Workflow

    W->>API: POST /api/v1/integrations/wazuh/alerts (X-API-Key)
    API->>VAL: Validate schema & check external_event_id
    alt Duplicate Event
        VAL-->>API: Existing event_id (idempotent 200 OK)
    else New Event
        VAL->>DB: INSERT INTO security_events (raw + normalized)
        VAL->>COR: Evaluate deterministic correlation rules
        alt Matches Open Incident Window
            COR->>DB: Link event via incident_events
        else New Incident Threshold Met
            COR->>DB: INSERT INTO incidents + incident_events
            COR->>N8N: Trigger Workflow A (if High/Critical)
        end
        API-->>W: 201 Created (event_id, incident_id)
    end
```

---

## 3. LangGraph Multi-Agent Investigation & Human Approval Flow

```mermaid
flowchart TD
    START(["START: Incident Context"]) --> LA["Log Analyst Agent"]
    LA --> CA["Correlation Agent (Deterministic + Explanation)"]
    CA --> TH["Threat Hunter Agent (MITRE ATT&CK)"]
    TH --> IA["Incident Analyst Agent (Summary + Deterministic Risk Score)"]
    IA --> ES{"Evidence Sufficiency Check"}
    ES -->|"Sufficient Evidence"| RA["Response Advisor Agent"]
    ES -->|"Insufficient / Uncertain"| RA_LIM["Response Advisor (Flag Limitations & Missing Telemetry)"]
    RA --> PERSIST["Persist Investigation, Evidence & Techniques"]
    RA_LIM --> PERSIST
    PERSIST --> HITL{"Human Analyst Review (Investigation Room)"}
    HITL -->|"Approved"| EXEC["POST /incidents/{id}/approvals -> n8n Workflow B"]
    HITL -->|"Rejected"| AUDIT["Record Rejection in audit_logs"]
    EXEC --> PUB(["END: Published & Audited"])
    AUDIT --> PUB
```
