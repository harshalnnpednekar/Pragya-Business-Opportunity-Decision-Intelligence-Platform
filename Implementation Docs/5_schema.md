# PRAGYA — schema.md

How the data looks. PostgreSQL = system of record. Parquet + DuckDB = analytical data. pgvector = embeddings.

---

## 1. Conventions

- Primary keys: `id UUID` (v7 preferred) default `gen_random_uuid()`.
- Every org-owned table has `organization_id UUID NOT NULL REFERENCES organizations(id)` + index.
- Timestamps: `created_at`, `updated_at` (`timestamptz`, default `now()`); soft-delete `deleted_at` where retention requires.
- Actor columns: `created_by`, `updated_by` → `users(id)`.
- Enums implemented as PostgreSQL `ENUM` or `TEXT + CHECK` (prefer CHECK for easier migrations).
- Money: `NUMERIC(18,2)` + `currency CHAR(3)`. Ratios/scores: `NUMERIC(6,4)`. Flexible payloads: `JSONB`.
- Naming: snake_case, plural table names, `*_id` FKs.
- Changes **only** via Alembic migrations.
- Composite FKs `(organization_id, id)` on child tables to prevent cross-org references (or service-level enforcement + tests).

## 2. Entity Overview

```mermaid
erDiagram
 ORGANIZATION ||--o{ MEMBERSHIP : has
 USER ||--o{ MEMBERSHIP : joins
 ORGANIZATION ||--o{ DATASET : owns
 DATASET ||--o{ DATASET_VERSION : contains
 DATASET_VERSION ||--o{ QUALITY_REPORT : has
 ORGANIZATION ||--o{ BUSINESS_KPI : defines
 ORGANIZATION ||--o{ INVESTIGATION : owns
 INVESTIGATION ||--o{ INVESTIGATION_RUN : executes
 INVESTIGATION_RUN ||--o{ EXECUTION_LOG : logs
 INVESTIGATION_RUN ||--o{ FINDING : produces
 FINDING }o--o{ HYPOTHESIS : relates
 FINDING ||--o{ OPPORTUNITY_EVIDENCE : supports
 OPPORTUNITY ||--o{ OPPORTUNITY_EVIDENCE : references
 OPPORTUNITY ||--o{ DECISION : receives
 DECISION ||--o| INITIATIVE : creates
 INITIATIVE ||--o{ TASK : contains
 INITIATIVE ||--o{ MILESTONE : has
 INITIATIVE ||--o{ INITIATIVE_KPI : tracks
 INITIATIVE_KPI ||--o{ OUTCOME : measures
 BUSINESS_KPI ||--o{ INITIATIVE_KPI : defines
 ORGANIZATION ||--o{ DOCUMENT : owns
 DOCUMENT ||--o{ DOCUMENT_CHUNK : contains
 ORGANIZATION ||--o{ MONITORING_RULE : configures
 ORGANIZATION ||--o{ REPORT : owns
 ORGANIZATION ||--o{ AUDIT_LOG : records
```

**Provenance chain (queryable via joins):**
`dataset_versions → investigation_runs → findings → opportunity_evidence → opportunities → decisions → initiatives → initiative_kpis → outcomes → business_kpis`

## 3. Tables (PostgreSQL)

### 3.1 Identity & Tenancy

**users**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| email | citext UNIQUE NOT NULL | |
| password_hash | text NOT NULL | Argon2id |
| full_name | text | |
| is_active | bool default true | |
| last_login_at | timestamptz | |
| created_at / updated_at | timestamptz | |

**organizations**
| id uuid PK | name text | slug text UNIQUE | industry text | currency char(3) default 'INR' | locale text default 'en-IN' | fiscal_year_start_month smallint | settings jsonb (weights, thresholds, retention) | created_at/updated_at |

**memberships**
| id | organization_id | user_id | role text CHECK IN ('admin','analyst','manager','executive','viewer') | status ('active','invited','disabled') | invited_by | created_at |
UNIQUE(organization_id, user_id).

**role_permissions** (configurable RBAC)
| id | organization_id | role | permission text (e.g. `dataset:upload`) | allowed bool | UNIQUE(org, role, permission) |

**refresh_tokens**
| id | user_id | token_hash | expires_at | revoked_at | user_agent | ip |

### 3.2 Data Workspace

**datasets**
| id | organization_id | name | description | source_type ('upload','connector') | owner_id | current_version_id (FK, nullable) | tags text[] | created_at/updated_at | deleted_at |
UNIQUE(organization_id, name).

**dataset_versions**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| organization_id | uuid | |
| dataset_id | uuid FK | |
| version_number | int | UNIQUE(dataset_id, version_number) |
| parent_version_id | uuid FK null | lineage |
| storage_uri | text | e.g. `orgs/{org}/datasets/{ds}/v2.parquet` |
| raw_upload_uri | text null | original file |
| content_hash | text | sha256 of parquet |
| row_count | bigint | |
| column_count | int | |
| schema | jsonb | `[{name,type,role,nullable,description,format}]` |
| transformation_log | jsonb | ordered list of ops applied vs parent |
| profile | jsonb | column stats, correlations |
| status | text CHECK ('processing','ready','failed') | |
| created_by, created_at | | immutable after `ready` |

**quality_reports**
| id | organization_id | dataset_version_id | overall_score numeric(5,2) | dimension_scores jsonb `{completeness,validity,uniqueness,consistency,integrity,distribution,freshness}` | issues jsonb `[{severity,column,type,count,message,suggested_fix}]` | created_at |

**kpi definitions — business_kpis**
| id | organization_id | name | description | unit ('INR','%','count','ratio',…) | direction ('higher_better','lower_better') | formula_sql text null | default_dataset_id null | owner_id | created_at/updated_at | UNIQUE(org, name) |

### 3.3 Investigation

**investigations**
| id | organization_id | title | question text NOT NULL | trigger_type ('user_question','kpi_deviation','anomaly','schedule','opportunity','document','objective') | trigger_ref jsonb | dataset_version_ids uuid[] | related_kpi_id null | status ('draft','planned','running','completed','failed','archived') | feasibility jsonb `{status,reasons[],missing[]}` | plan jsonb | created_by | created_at/updated_at |

**investigation_runs**
| id | organization_id | investigation_id | run_number int | status ('queued','running','verifying','completed','failed','cancelled') | state jsonb (LangGraph checkpoint) | plan_snapshot jsonb | started_at | finished_at | error text | prompt_versions jsonb | llm_usage jsonb `{model,tokens_in,tokens_out,cost}` | triggered_by |
UNIQUE(investigation_id, run_number).

**execution_logs**
| id | organization_id | run_id | step_index int | tool text ('sql','eda','stats','ml','forecast','nlp','docs','verify','llm') | input jsonb | sql_text text null | params_hash text | output_ref text/jsonb | status ('ok','error','timeout','denied') | rows_returned int | duration_ms int | error text | retry_of null | created_at |

**analytical_results** (stored computation outputs)
| id | organization_id | run_id | execution_log_id | tool | method | inputs jsonb | computation jsonb `{sql|code, hash}` | outputs jsonb `{tables,metrics,charts}` | stats jsonb `{n,effect_size,ci,p_value,assumptions}` | warnings jsonb | limitations jsonb | created_at |

**findings**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| organization_id | uuid | |
| investigation_id, run_id | uuid FK | |
| title | text | |
| description | text | narrative (numbers must match results) |
| analysis_type | text CHECK ('descriptive','diagnostic','predictive','causal') | |
| dataset_version_ids | uuid[] | provenance |
| result_ids | uuid[] | → analytical_results |
| method | text | |
| confidence | text CHECK ('low','medium','high') + `confidence_score numeric(4,3)` | |
| assumptions | jsonb | |
| limitations | jsonb | |
| verification | jsonb | `[{check,status,detail}]` |
| status | text CHECK ('draft','verified','inconclusive','rejected') | |
| created_at | | |

**hypotheses**
| id | organization_id | investigation_id | statement | status ('open','supported','refuted','inconclusive') | rationale | created_at |
**finding_hypotheses**: (finding_id, hypothesis_id, relation 'supports'/'refutes'/'related').

### 3.4 Opportunities

**opportunities**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| organization_id | uuid | |
| title | text NOT NULL | |
| description | text | |
| category | text CHECK IN ('revenue_growth','cost_reduction','customer_retention','process_efficiency','operational_risk_reduction','resource_optimization','customer_experience','product_service_improvement') | |
| origin | text CHECK ('finding','manual','monitoring','document','external') | |
| origin_ref | uuid null | |
| impact_low / impact_base / impact_high | numeric(18,2) | range, never a single point |
| impact_unit | text | INR / % / hours / customers |
| impact_basis | text | method + assumptions |
| confidence | numeric(4,3) | 0–1 |
| effort | numeric(4,3) | normalized 0–1 |
| risk | numeric(4,3) | |
| urgency | numeric(4,3) | |
| dependency_complexity | numeric(4,3) | |
| estimated_cost | numeric(18,2) null | |
| time_to_benefit_days | int | |
| dependencies | jsonb | |
| priority_score | numeric(6,4) | computed |
| priority_breakdown | jsonb | `{inputs, weights, result, formula_version}` |
| status | text CHECK (10 lifecycle states) | |
| owner_id | uuid null | |
| ai_drafted | bool | |
| confirmed_by / confirmed_at | | for AI-draft confirmation |
| created_by, created_at, updated_at | | |

**opportunity_evidence**: id, organization_id, opportunity_id, finding_id, note, created_at; UNIQUE(opportunity_id, finding_id).
**opportunity_status_history**: id, organization_id, opportunity_id, from_status, to_status, changed_by, reason, changed_at.

### 3.5 Decisions

**decisions**
| id | organization_id | opportunity_id | decision text CHECK ('approve','reject','defer','modify','request_analysis') | decision_maker_id | reason text NOT NULL | alternatives jsonb `[{name,impact,cost,risk,notes}]` | evidence_snapshot jsonb (frozen copy of key evidence & scores at decision time) | modifications jsonb | defer_until date null | notes | decided_at | created_at |
Decisions are append-only (no UPDATE/DELETE except via audit-logged correction record).

### 3.6 Initiatives & Execution

**initiatives**
| id | organization_id | decision_id UNIQUE | opportunity_id | title | objective | scope | expected_outcome | status ('draft','planned','active','on_hold','completed','cancelled') | owner_id | budget numeric(18,2) | spent numeric(18,2) default 0 | currency | start_date | due_date | progress_pct numeric(5,2) | risks jsonb | ai_drafted bool | confirmed_by/at | created_at/updated_at |

**initiative_members**: initiative_id, user_id, role_in_initiative.

**milestones**: id, organization_id, initiative_id, title, due_date, status ('pending','achieved','missed'), achieved_at, depends_on uuid[].

**tasks**
| id | organization_id | initiative_id | milestone_id null | title | description | owner_id | due_date | status ('todo','in_progress','blocked','done') | priority ('low','medium','high','critical') | depends_on uuid[] | completed_by | completed_at | created_at/updated_at |

**initiative_kpis**
| id | organization_id | initiative_id | business_kpi_id | baseline_value | baseline_period_start/end | baseline_source | target_value | target_date | direction | created_at |

### 3.7 Impact

**outcomes**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| organization_id | uuid | |
| initiative_kpi_id | uuid FK | |
| measurement_period_start/end | date | |
| actual_value | numeric(18,4) | |
| classification | text CHECK ('estimated','influenced','realized','verified') | |
| realized_value | numeric(18,2) null | monetary/operational value |
| method | text | how measured |
| data_source | text / dataset_version_id | |
| uncertainty | jsonb | interval, caveats |
| attribution_limitations | text NOT NULL | required |
| owner_id | uuid | |
| verified_by / verified_at | | required when classification = verified |
| corrective_actions | jsonb | |
| created_at | | |
`outcome_classification_history` tracks reclassification with actor and reason.

### 3.8 Reports, Documents, Monitoring, Governance

**reports**: id, organization_id, type ('investigation','stakeholder_briefing','opportunity_summary','decision','performance'), title, audience_role, source_refs jsonb (finding/run ids), content_md text, storage_uri, status, generated_by ('user','ai'), created_by, created_at.

**documents**: id, organization_id, name, mime, storage_uri, version int, uploaded_by, status ('processing','ready','failed'), access_roles text[], metadata jsonb, created_at.
**document_chunks**: id, organization_id, document_id, chunk_index, page_number, text, token_count, embedding `vector(384|768)`, metadata jsonb. Index: `ivfflat/hnsw (embedding vector_cosine_ops)`; filter always includes `organization_id`.

**monitoring_rules**: id, organization_id, name, kpi_id, dataset_id, condition jsonb (threshold/anomaly), schedule (cron), action ('alert','trigger_investigation'), enabled, created_by.
**monitoring_events**: id, organization_id, rule_id, detected_at, payload jsonb, status ('new','acknowledged','investigating','closed'), investigation_id null.

**audit_logs** (append-only)
| id | organization_id | actor_id | action text (`decision.recorded`, `role.changed`, `dataset.deleted`…) | entity_type | entity_id | before jsonb | after jsonb | ip | user_agent | request_id | created_at |

**sql_query_logs** can be a view over `execution_logs` where tool='sql'.

## 4. Indexes (minimum)

| Table | Index |
|---|---|
| memberships | (organization_id, user_id) unique |
| datasets | (organization_id, name) unique |
| dataset_versions | (dataset_id, version_number) unique; (organization_id, created_at) |
| investigations | (organization_id, status, created_at desc) |
| investigation_runs | (investigation_id, run_number) unique |
| execution_logs | (run_id, step_index) |
| findings | (organization_id, status); GIN(dataset_version_ids) |
| opportunities | (organization_id, status, priority_score desc); (organization_id, category); (owner_id) |
| decisions | (opportunity_id, decided_at desc) |
| initiatives | (organization_id, status); (owner_id); UNIQUE(decision_id) |
| tasks | (initiative_id, status); (owner_id, due_date) |
| outcomes | (initiative_kpi_id, measurement_period_end desc) |
| audit_logs | (organization_id, created_at desc); (entity_type, entity_id) |
| document_chunks | HNSW on embedding; (organization_id, document_id) |

## 5. Core DDL (illustrative; Alembic is source of truth)

```sql
CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS vector;   -- when documents arrive

CREATE TABLE organizations (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL, slug text UNIQUE NOT NULL,
  industry text, currency char(3) NOT NULL DEFAULT 'INR',
  locale text NOT NULL DEFAULT 'en-IN',
  settings jsonb NOT NULL DEFAULT '{}',
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE dataset_versions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id uuid NOT NULL REFERENCES organizations(id),
  dataset_id uuid NOT NULL REFERENCES datasets(id),
  version_number int NOT NULL,
  parent_version_id uuid REFERENCES dataset_versions(id),
  storage_uri text NOT NULL, content_hash text NOT NULL,
  row_count bigint NOT NULL, column_count int NOT NULL,
  schema jsonb NOT NULL, transformation_log jsonb NOT NULL DEFAULT '[]',
  profile jsonb, status text NOT NULL CHECK (status IN ('processing','ready','failed')),
  created_by uuid REFERENCES users(id),
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (dataset_id, version_number)
);

CREATE TABLE opportunities (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id uuid NOT NULL REFERENCES organizations(id),
  title text NOT NULL, description text,
  category text NOT NULL CHECK (category IN (
    'revenue_growth','cost_reduction','customer_retention','process_efficiency',
    'operational_risk_reduction','resource_optimization','customer_experience',
    'product_service_improvement')),
  origin text NOT NULL, origin_ref uuid,
  impact_low numeric(18,2), impact_base numeric(18,2), impact_high numeric(18,2),
  CHECK (impact_low <= impact_base AND impact_base <= impact_high),
  impact_unit text, impact_basis text,
  confidence numeric(4,3) CHECK (confidence BETWEEN 0 AND 1),
  effort numeric(4,3) CHECK (effort BETWEEN 0 AND 1),
  risk numeric(4,3) CHECK (risk BETWEEN 0 AND 1),
  urgency numeric(4,3) CHECK (urgency BETWEEN 0 AND 1),
  dependency_complexity numeric(4,3) CHECK (dependency_complexity BETWEEN 0 AND 1),
  time_to_benefit_days int,
  priority_score numeric(6,4), priority_breakdown jsonb,
  status text NOT NULL DEFAULT 'new' CHECK (status IN (
    'new','investigating','ready_for_review','accepted','rejected','deferred',
    'in_implementation','completed','measured','archived')),
  owner_id uuid REFERENCES users(id), ai_drafted boolean NOT NULL DEFAULT false,
  created_by uuid REFERENCES users(id),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE outcomes (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id uuid NOT NULL REFERENCES organizations(id),
  initiative_kpi_id uuid NOT NULL REFERENCES initiative_kpis(id),
  measurement_period_start date NOT NULL, measurement_period_end date NOT NULL,
  actual_value numeric(18,4) NOT NULL,
  classification text NOT NULL CHECK (classification IN ('estimated','influenced','realized','verified')),
  method text NOT NULL, attribution_limitations text NOT NULL,
  verified_by uuid REFERENCES users(id), verified_at timestamptz,
  CHECK (classification <> 'verified' OR (verified_by IS NOT NULL AND verified_at IS NOT NULL)),
  created_at timestamptz NOT NULL DEFAULT now()
);
```

## 6. Status Transition Tables

**Opportunity:** new→investigating | ready_for_review; investigating→ready_for_review; ready_for_review→accepted|rejected|deferred|investigating; deferred→ready_for_review|archived; accepted→in_implementation; in_implementation→completed; completed→measured; measured→archived; rejected→archived.
**Initiative:** draft→planned→active↔on_hold→completed; any→cancelled.
**Task:** todo→in_progress↔blocked→done; done→in_progress (reopen, logged).
**Run:** queued→running→verifying→completed; any active→failed|cancelled.
Enforced in domain services; every change appends history/audit.

## 7. Analytical Storage (Parquet / DuckDB)

- Path: `orgs/{org_id}/datasets/{dataset_id}/v{n}.parquet`, ZSTD compression, row groups ~128k, typed columns per `schema`.
- Manifest `v{n}.manifest.json`: `{dataset_id, version, parent, ops[], row_count, schema, content_hash, created_at}`.
- DuckDB: no persistent DB file required for MVP. Per-query connection registers views: `CREATE VIEW {alias} AS SELECT * FROM read_parquet('{path}')` (done by the trusted layer, not user SQL).
- Optional result cache table `analytics_cache(sql_hash, dataset_version_ids, result_uri, created_at)` in PostgreSQL.
- Derived tables (aggregates, features) stored as additional Parquet with lineage to source version.

## 8. Retrieval (pgvector) & Knowledge Links

- `document_chunks.embedding` for documents; optionally `findings.embedding` / `investigations.embedding` for "similar previous investigations".
- Retrieval always filtered by `organization_id` and role-based `access_roles`.
- **Knowledge graph (initial):** no separate store. Relations are the FK chain above; a `graph_edges` view may union (src_type, src_id, dst_type, dst_id, rel) for NetworkX export; Neo4j only if justified later.

## 9. Data Integrity Rules

1. Org isolation: every query filters by `organization_id`; tests prove cross-org reads/writes fail.
2. Dataset versions immutable once `ready`.
3. A finding must reference ≥1 `dataset_version_id` and ≥1 `analytical_result`.
4. Opportunity impact is a range (`low ≤ base ≤ high`).
5. Initiative requires an approving decision (`approve` or `modify`).
6. Outcome requires `attribution_limitations`; `verified` requires reviewer + timestamp.
7. Decisions append-only; corrections create new records referencing the old.
8. Rejected/archived records are retained (never hard-deleted except via retention policy and audit-logged deletion).
9. All status changes write history; all security-relevant actions write `audit_logs`.
10. AI-drafted records carry `ai_drafted=true` until a human confirms.

## 10. Sample Seed Data (for demos/tests)

- Org "Demo Retail Pvt Ltd" (INR), users for each role.
- Dataset `campaigns_q3` (22 campaigns; columns: campaign_id, campaign, channel, date, spend, clicks, conversions, revenue) with injected issues: 12 duplicate rows, ~4% missing `channel`.
- KPIs: Cost per Acquisition (lower_better, INR), Conversion Rate (higher_better, %), Retention (higher_better, %).
- Golden expected outputs stored alongside tests (e.g., cost-per-conversion by campaign, median, outlier set) for analytical test assertions.
