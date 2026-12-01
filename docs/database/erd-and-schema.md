# Deliverable 5: Database ERD and Schema

**Database Engine:** Neon PostgreSQL (PostgreSQL 16+)  
**ORM / Migrations:** SQLAlchemy 2.x (`asyncpg`) + Alembic  
**Design Rules:** UUID primary keys, UTC `TIMESTAMPTZ` timestamps, `JSONB` for structured payloads, strict foreign keys, and indexes on query/filter paths.

---

## 1. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    users ||--o{ incidents : "assigned_to"
    users ||--o{ response_actions : "approved_by"
    users ||--o{ audit_logs : "actor"

    security_events ||--o{ incident_events : "linked_in"
    incidents ||--o{ incident_events : "contains"

    incidents ||--o{ investigations : "has"
    investigations ||--o{ agent_runs : "executes"
    investigations ||--o{ evidence : "cites"
    investigations ||--o{ attack_techniques : "maps"
    investigations ||--o{ response_actions : "proposes"

    incidents ||--o{ response_actions : "tracks"
    incidents ||--o{ automation_runs : "triggers"
    response_actions ||--o{ automation_runs : "executes_via"

    users {
        uuid id PK
        varchar email UK
        varchar full_name
        varchar password_hash
        varchar role
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    security_events {
        uuid id PK
        varchar external_event_id UK
        varchar source
        varchar agent_id
        varchar agent_name
        varchar rule_id
        integer rule_level
        varchar rule_description
        varchar src_ip
        varchar dst_ip
        varchar username
        varchar event_category
        jsonb raw_payload
        jsonb normalized_payload
        timestamptz occurred_at
        timestamptz ingested_at
    }

    incidents {
        uuid id PK
        varchar title
        text summary
        varchar status
        varchar severity
        integer risk_score
        numeric confidence_score
        uuid assigned_to FK
        timestamptz first_seen_at
        timestamptz last_seen_at
        timestamptz closed_at
        timestamptz created_at
        timestamptz updated_at
    }

    incident_events {
        uuid id PK
        uuid incident_id FK
        uuid event_id FK
        varchar correlation_rule
        timestamptz linked_at
    }

    investigations {
        uuid id PK
        uuid incident_id FK
        varchar status
        varchar trigger_type
        text executive_summary
        jsonb limitations
        boolean evidence_sufficient
        timestamptz started_at
        timestamptz completed_at
        timestamptz created_at
    }

    agent_runs {
        uuid id PK
        uuid investigation_id FK
        varchar agent_name
        integer step_order
        varchar status
        jsonb input_summary
        jsonb output_payload
        text error_message
        integer duration_ms
        timestamptz started_at
        timestamptz completed_at
    }

    evidence {
        uuid id PK
        uuid investigation_id FK
        uuid event_id FK
        varchar evidence_type
        text description
        jsonb artifact_data
        varchar integrity_hash
        timestamptz created_at
    }

    attack_techniques {
        uuid id PK
        uuid investigation_id FK
        varchar tactic
        varchar technique_id
        varchar technique_name
        numeric confidence
        jsonb evidence_ids
        text rationale
        timestamptz created_at
    }

    response_actions {
        uuid id PK
        uuid incident_id FK
        uuid investigation_id FK
        varchar action_type
        varchar priority
        text description
        text operational_risk
        varchar approval_status
        uuid approved_by FK
        text approval_comment
        timestamptz approved_at
        timestamptz created_at
    }

    automation_runs {
        uuid id PK
        uuid incident_id FK
        uuid response_action_id FK
        varchar workflow_name
        varchar idempotency_key UK
        varchar status
        varchar external_reference
        jsonb request_payload
        jsonb response_payload
        timestamptz triggered_at
        timestamptz completed_at
    }

    audit_logs {
        uuid id PK
        uuid actor_id FK
        varchar action
        varchar resource_type
        uuid resource_id
        jsonb details
        varchar ip_address
        timestamptz created_at
    }
```

---

## 2. Table Specifications & Indexing Strategy

| Table | Key Constraints & Indexes |
|---|---|
| `users` | `email` UNIQUE; index on `role` |
| `security_events` | `external_event_id` UNIQUE (deduplication); indexes on `(occurred_at DESC)`, `src_ip`, `agent_id`, `rule_id`, GIN index on `normalized_payload` |
| `incidents` | Indexes on `(status, severity)`, `(created_at DESC)`, `assigned_to` |
| `incident_events` | Composite UNIQUE `(incident_id, event_id)`; index on `event_id` |
| `investigations` | Index on `(incident_id, created_at DESC)`, `status` |
| `agent_runs` | Index on `(investigation_id, step_order)` |
| `evidence` | Index on `investigation_id`, `event_id` |
| `attack_techniques` | Index on `investigation_id`, `technique_id` |
| `response_actions` | Index on `(incident_id, approval_status)` |
| `automation_runs` | `idempotency_key` UNIQUE; index on `(incident_id, status)` |
| `audit_logs` | Append-only semantics; indexes on `(resource_type, resource_id)`, `(created_at DESC)`, `actor_id` |

Full executable PostgreSQL DDL is maintained in [database/schema.sql](../../database/schema.sql).
