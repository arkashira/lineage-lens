# STORIES.md
**Project:** lineage‑lens  
**Product Type:** Data Governance Platform – Automated data validation, lineage tracking, and quality monitoring for Business Intelligence (BI) reporting.  

---  

## Epic 1 – Core Data Lineage Capture (MVP)

| # | User Story |
|---|------------|
| **1.1** | **As a** Data Engineer, **I want** the system to automatically ingest schema metadata from supported data sources (e.g., Snowflake, Redshift, BigQuery, PostgreSQL), **so that** lineage graphs are generated without manual effort. |
| **1.2** | **As a** Data Engineer, **I want** lineage relationships to be visualized as an interactive directed graph, **so that** I can quickly understand upstream/downstream dependencies of any table or view. |
| **1.3** | **As a** Data Engineer, **I want** the platform to store lineage snapshots daily, **so that** I can compare changes over time and detect accidental schema drift. |
| **1.4** | **As a** Data Engineer, **I want** an API endpoint (`GET /lineage/{entity}`) that returns JSON‑LD lineage data for a given table/view, **so that** downstream tools can programmatically consume the lineage. |

### Acceptance Criteria (shared)

- Supported connectors: Snowflake, Redshift, BigQuery, PostgreSQL (configurable via YAML/Env).  
- Metadata extraction runs on a configurable schedule (default: 24 h).  
- Graph UI supports pan/zoom, node hover tooltip with basic metadata (owner, last refreshed, row count).  
- Snapshot storage retains at least 30 days of history; older snapshots can be purged via admin UI.  
- API returns a valid JSON‑LD document conforming to the W3C Provenance Ontology (PROV‑O).  
- All operations succeed with ≤ 5 seconds latency for typical enterprise schemas (< 5 k tables).  

---  

## Epic 2 – Automated Data Validation (MVP)

| # | User Story |
|---|------------|
| **2.1** | **As a** Data Analyst, **I want** to define validation rules (e.g., NOT NULL, range checks, regex) on source tables through a UI wizard, **so that** I can enforce business‑critical data quality without writing SQL. |
| **2.2** | **As a** Data Analyst, **I want** the platform to execute those rules on a nightly run and surface failures, **so that** I can act before reports are generated. |
| **2.3** | **As a** Data Analyst, **I want** a dashboard that shows rule‑level pass/fail trends over time, **so that** I can spot deteriorating data quality early. |
| **2.4** | **As a** Data Analyst, **I want** to receive Slack/email alerts when a rule fails, **so that** the responsible owner is notified instantly. |

### Acceptance Criteria

- Rule types: NOT NULL, UNIQUE, CHECK (custom SQL expression), REGEX, VALUE‑IN‑SET.  
- UI wizard validates rule syntax before saving.  
- Validation engine runs in parallel using vLLM‑style batch processing to handle > 10 M rows within 10 min.  
- Dashboard displays: total rules, pass % per run, trend chart (30‑day moving average).  
- Alert routing configurable per rule (owner email, Slack channel, webhook).  
- Failures include sample rows (≤ 100) and a link to the affected lineage node.  

---  

## Epic 3 – Data Quality Monitoring & Reporting (MVP)

| # | User Story |
|---|------------|
| **3.1** | **As a** BI Manager, **I want** a “Data Health Score” per dataset that aggregates validation results, freshness, and lineage stability, **so that** I can prioritize remediation efforts. |
| **3.2** | **As a** BI Manager, **I want** scheduled PDF/HTML reports (weekly, monthly) that summarize data health across all BI sources, **so that** executive stakeholders receive a concise status update. |
| **3.3** | **As a** BI Manager, **I want** the ability to tag datasets with business domains (e.g., Finance, Marketing) and filter health dashboards by tag, **so that** I can focus on specific areas. |
| **3.4** | **As a** BI Manager, **I want** the platform to expose a Grafana data source plugin, **so that** existing monitoring dashboards can embed lineage‑lens metrics. |

### Acceptance Criteria

- Health Score = weighted sum: validation pass % (40 %), data freshness (30 %), lineage change frequency (30 %).  
- Scores displayed on a heat‑map matrix (datasets vs. domains).  
- Report generation uses a templating engine (e.g., Jinja2) and is delivered via configurable email list or S3 bucket.  
- Tagging UI supports hierarchical tags and bulk assignment.  
- Grafana plugin provides metrics: `lineage_lens.validation_pass_rate`, `lineage_lens.freshness_seconds`, `lineage_lens.lineage_changes`.  

---  

## Epic 4 – Security, Access Control & Auditing (Post‑MVP)

| # | User Story |
|---|------------|
| **4.1** | **As an** Admin, **I want** role‑based access control (RBAC) so that only authorized users can create/modify validation rules or view lineage of sensitive tables. |
| **4.2** | **As an** Admin, **I want** all actions (rule edits, schema imports, alert dismissals) logged with user, timestamp, and IP, **so that** we have a complete audit trail. |
| **4.3** | **As an** Security Officer, **I want** data at rest encrypted with customer‑managed keys, **so that** we meet compliance requirements. |
| **4.4** | **As an** Security Officer, **I want** the ability to mask sensitive column values in validation failure samples, **so that** no PII is exposed in alerts. |

### Acceptance Criteria

- RBAC model supports three built‑in roles (Admin, Engineer, Analyst) plus custom roles.  
- Audit logs stored in immutable append‑only store (e.g., CloudWatch Logs or Elasticsearch) and searchable via UI.  
- Encryption uses AWS KMS or equivalent; key ID configurable per deployment.  
- Masking configurable per column (e.g., replace with `****` or hash).  

---  

## Epic 5 – Extensibility & Integrations (Future)

| # | User Story |
|---|------------|
| **5.1** | **As a** Platform Engineer, **I want** a plugin SDK so that third‑party connectors (e.g., Databricks, Azure Synapse) can be added without core code changes. |
| **5.2** | **As a** Data Scientist, **I want** a Python client library to query lineage and validation results programmatically, **so that** I can embed checks in notebooks. |
| **5.3** | **As a** DevOps Engineer, **I want** Helm charts and Terraform modules for one‑click deployment to Kubernetes/EKS, **so that** we can spin up environments consistently. |

### Acceptance Criteria

- SDK provides `register_connector(name, fetch_metadata_fn)` hook.  
- Python client (`lineage_lens_client`) supports `get_lineage()`, `run_validation()`, `get_health_score()`.  
- Helm chart includes configurable secrets for DB connections, KMS key, and alert destinations.  

---  

## Prioritization for MVP (First Release)

1. **Epic 1 – Core Data Lineage Capture** (Stories 1.1‑1.4)  
2. **Epic 2 – Automated Data Validation** (Stories 2.1‑2.4)  
3. **Epic 3 – Data Quality Monitoring & Reporting** (Stories 3.1‑3.4)  

Post‑MVP work will focus on security, extensibility, and broader integrations (Epics 4‑5).  

---  

*End of STORIES.md*
