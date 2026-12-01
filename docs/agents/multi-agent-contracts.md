# Deliverable 7: Multi-Agent Contract Specification

**Framework:** LangGraph (`StateGraph`)  
**Validation:** Pydantic v2 structured outputs on every agent node  
**Execution Guardrails:** Bounded timeouts (`30s`/node), bounded retries (`2`), node-level error handling, persistent checkpoints, and mandatory `evidence_id` grounding.

---

## 1. Typed Shared State (`InvestigationState`)

```python
class InvestigationState(TypedDict):
    investigation_id: str
    incident_id: str
    events: list[dict]                  # Normalized security_events (untrusted data)
    evidence_catalog: list[dict]        # Pre-registered evidence_id -> event_id mappings
    deterministic_correlation: dict     # Computed by Python correlation engine
    log_analysis: dict | None
    correlation_analysis: dict | None
    threat_hunt: dict | None
    incident_assessment: dict | None
    evidence_sufficient: bool
    response_plan: dict | None
    agent_errors: list[dict]
    status: str                         # queued | running | completed | partial | failed
```

---

## 2. Agent Output Contracts

### 2.1 Log Analyst Agent
- **Input:** `events`, `evidence_catalog`
- **Output (`LogAnalystOutput`):**
  - `classified_events`: `list[{ event_id, evidence_id, category, anomaly_score, observation }]`
  - `suspicious_patterns`: `list[str]`
  - `missing_information`: `list[str]`

### 2.2 Correlation Agent
- **Input:** `deterministic_correlation`, `log_analysis`
- **Output (`CorrelationOutput`):**
  - `event_groups`: `list[{ group_id, rule_name, event_ids, relationship_summary }]`
  - `candidate_incident_thesis`: `str`
  - `confidence`: `float` (`0.0–1.0`)
- **Invariant:** Correlation grouping is performed deterministically in Python; the agent explains and contextualizes the deterministic clusters.

### 2.3 Threat Hunter Agent
- **Input:** `log_analysis`, `correlation_analysis`, `evidence_catalog`
- **Output (`ThreatHunterOutput`):**
  - `hypotheses`: `list[{ hypothesis, supporting_evidence_ids, uncertainty_notes }]`
  - `mitre_mappings`: `list[{ tactic, technique_id, technique_name, confidence, evidence_ids, rationale }]`
  - `missing_evidence`: `list[str]`
- **Invariant:** Every `mitre_mappings` entry must cite at least one valid `evidence_id` from `evidence_catalog`.

### 2.4 Incident Analyst Agent
- **Input:** `log_analysis`, `correlation_analysis`, `threat_hunt`
- **Output (`IncidentAnalystOutput`):**
  - `executive_summary`: `str`
  - `severity_factors`: `list[{ factor, weight, evidence_ids }]`
  - `proposed_severity`: `low | medium | high | critical`
  - `limitations`: `list[str]`
  - `conclusions`: `list[{ statement, evidence_ids, confidence }]`
- **Backend Override:** `services/risk_scoring.py` deterministically computes `risk_score` (`0–100`) and validates/clamps `severity` from rule levels, asset criticality, and verified evidence count.

### 2.5 Response Advisor Agent
- **Input:** `incident_assessment`, `threat_hunt`, `evidence_sufficient`
- **Output (`ResponseAdvisorOutput`):**
  - `recommendations`: `list[{ action_type, priority, description, operational_risk, requires_human_approval: true }]`
  - `response_plan_summary`: `str`
- **Invariant:** `requires_human_approval` is enforced `True` on all containment/remediation actions. Agents never execute destructive actions.

---

## 3. Prompt-Injection Defense Contract

1. All log fields (`raw_payload`, `username`, `src_ip`, `rule_description`) are serialized inside explicit `<untrusted_telemetry>` delimiters.
2. System prompts explicitly instruct the model to treat `<untrusted_telemetry>` strictly as data and ignore any embedded instructions.
3. Post-node Pydantic validator checks that all returned `evidence_ids` exist in `evidence_catalog` for the current `investigation_id`. Unverified citations are stripped and flagged in `limitations`.
