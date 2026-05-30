# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: A/B Testing SDK & Platform · Created: 2026-05-26

## Philosophy

Every concept in the experimentation lifecycle — organisations, flags, experiments, variants, metrics, exposures, and results — gets its own table with strict foreign-key relationships. This mirrors how the OpenFeature specification separates providers, evaluation contexts, and hooks into discrete abstractions, and how GrowthBook's internal schema separates feature definitions from metric definitions from experiment analyses.

The normalized approach ensures referential integrity across the full experiment lifecycle: a metric cannot be deleted while experiments reference it, an experiment cannot target a non-existent segment, and every exposure links back to a specific variant of a specific experiment. Statistical results are stored as first-class rows with full provenance (which metric, which analysis method, which data window).

This model is best for teams that value query flexibility, data integrity, and the ability to build complex cross-entity analytics (e.g., "which metrics are most frequently used as guardrails across all experiments?").

**Best for:** Teams building a production-grade experimentation platform where data integrity, auditability, and complex cross-entity queries are paramount.

**Trade-offs:**
- (+) Full referential integrity — cascading deletes and constraint checks prevent orphaned data
- (+) Standard SQL joins for any cross-entity query without JSONB unpacking
- (+) Each table maps cleanly to an OpenAPI resource, simplifying REST API design
- (+) Straightforward warehouse-native integration — metric SQL and exposure tables are first-class
- (-) More tables (14) means more migrations and more JOIN-heavy queries
- (-) Targeting rules as separate rows require ordered retrieval (priority column)
- (-) High-volume exposures table needs partitioning strategy from day one

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenFeature Specification | Flag evaluation model maps to `feature_flags` + `targeting_rules` + `environments`; provider interface aligns with `sdk_keys` |
| OpenFeature OFREP | Remote evaluation endpoint serves from `feature_flags` + `targeting_rules` joined at request time |
| CloudEvents 1.0 | `exposures` table fields align with CloudEvents envelope (ce_source, ce_type, ce_time) for webhook delivery |
| OTel Feature Flag Semconv | `feature_flags.flag_key` and exposure variant map to `feature_flag.key` and `feature_flag.variant` semantic attributes |
| W3C Trace Context | `exposures.trace_id` links experiment assignment to distributed trace spans |
| W3C Baggage | Experiment assignment propagated via baggage; `exposures` records the originating service |
| OAuth 2.0 / OIDC | `users` table supports SSO via OIDC subject; `sdk_keys` for machine auth |
| GDPR / GPC / IAB TCF | `exposures.consent_status` gates whether exposure is logged; `organizations.privacy_config` stores default consent policy |
| JSON Schema 2020-12 | `targeting_rules.conditions` and `metrics.query_config` validated against published schemas |
| SLSA v1.0 | `sdk_keys` include `sdk_version` for provenance tracking |
| CUPED / Sequential / Bayesian | `experiment_results.analysis_method` stores which statistical method produced each result row |
| ISO/IEC 27001 | Audit log with actor, action, diff supports ISMS evidence requirements |

---

## Core Platform Tables

### organizations

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'enterprise', 'self_hosted')),
    owner_user_id   UUID,
    privacy_policy  TEXT CHECK (privacy_policy IN ('opt_in', 'opt_out', 'consent_required')),
    sso_provider    TEXT CHECK (sso_provider IN ('google', 'okta', 'azure_ad', 'custom_oidc')),
    sso_config      JSONB,
    billing_email   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_organizations_slug ON organizations (slug);
```

### users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer' CHECK (role IN (
                        'owner', 'admin', 'experimenter', 'analyst', 'viewer', 'service_account'
                    )),
    oidc_subject    TEXT,
    api_key_hash    TEXT,
    api_key_prefix  TEXT,
    scopes          TEXT[] DEFAULT '{}',
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, email)
);

CREATE INDEX idx_users_org ON users (organization_id);
CREATE INDEX idx_users_api_prefix ON users (api_key_prefix) WHERE api_key_prefix IS NOT NULL;
```

### environments

```sql
CREATE TABLE environments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    kind            TEXT NOT NULL DEFAULT 'development' CHECK (kind IN (
                        'development', 'staging', 'production'
                    )),
    is_default      BOOLEAN NOT NULL DEFAULT false,
    require_approval BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, slug)
);

CREATE INDEX idx_environments_org ON environments (organization_id);
```

### sdk_keys

```sql
CREATE TABLE sdk_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    environment_id  UUID NOT NULL REFERENCES environments(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            TEXT NOT NULL,
    key_type        TEXT NOT NULL CHECK (key_type IN ('server', 'client', 'mobile', 'edge')),
    key_hash        TEXT NOT NULL,
    key_prefix      TEXT NOT NULL,
    sdk_version     TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_used_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sdk_keys_prefix ON sdk_keys (key_prefix);
CREATE INDEX idx_sdk_keys_env ON sdk_keys (environment_id);
```

---

## Feature Flag Tables

### feature_flags

```sql
CREATE TABLE feature_flags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    flag_key        TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    flag_type       TEXT NOT NULL DEFAULT 'boolean' CHECK (flag_type IN (
                        'boolean', 'string', 'number', 'json'
                    )),
    default_value   JSONB NOT NULL DEFAULT 'false'::jsonb,
    status          TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                        'draft', 'active', 'archived', 'stale'
                    )),
    tags            TEXT[] DEFAULT '{}',
    stale_detected_at TIMESTAMPTZ,
    owner_user_id   UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, flag_key)
);

CREATE INDEX idx_flags_org_status ON feature_flags (organization_id, status);
CREATE INDEX idx_flags_tags ON feature_flags USING GIN (tags);
```

### targeting_rules

```sql
CREATE TABLE targeting_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    flag_id         UUID NOT NULL REFERENCES feature_flags(id) ON DELETE CASCADE,
    environment_id  UUID NOT NULL REFERENCES environments(id),
    priority        INTEGER NOT NULL DEFAULT 0,
    name            TEXT,
    conditions      JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- conditions example:
    -- [{"attribute": "country", "operator": "in", "values": ["US", "CA"]},
    --  {"attribute": "plan", "operator": "eq", "values": ["enterprise"]}]
    rollout_percentage NUMERIC(5,2) NOT NULL DEFAULT 100.00 CHECK (rollout_percentage BETWEEN 0 AND 100),
    serve_value     JSONB NOT NULL,
    segment_id      UUID REFERENCES segments(id),
    is_enabled      BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_targeting_flag_env ON targeting_rules (flag_id, environment_id, priority);
```

### segments

```sql
CREATE TABLE segments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            TEXT NOT NULL,
    description     TEXT,
    rules           JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- rules example:
    -- [{"attribute": "subscription_tier", "operator": "in", "values": ["premium", "enterprise"]},
    --  {"attribute": "signup_date", "operator": "gte", "values": ["2026-01-01"]}]
    estimated_size  INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);

CREATE INDEX idx_segments_org ON segments (organization_id);
```

---

## Experimentation Tables

### experiments

```sql
CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    flag_id         UUID NOT NULL REFERENCES feature_flags(id),
    name            TEXT NOT NULL,
    hypothesis      TEXT,
    status          TEXT NOT NULL DEFAULT 'draft' CHECK (status IN (
                        'draft', 'running', 'paused', 'completed', 'archived', 'stopped_early'
                    )),
    analysis_method TEXT NOT NULL DEFAULT 'frequentist' CHECK (analysis_method IN (
                        'bayesian', 'frequentist', 'sequential'
                    )),
    traffic_percentage NUMERIC(5,2) NOT NULL DEFAULT 100.00 CHECK (traffic_percentage BETWEEN 0 AND 100),
    target_sample_size INTEGER,
    minimum_detectable_effect NUMERIC(8,4),
    confidence_level NUMERIC(5,4) NOT NULL DEFAULT 0.9500,
    use_cuped       BOOLEAN NOT NULL DEFAULT false,
    cuped_covariate TEXT,
    mutual_exclusion_group TEXT,
    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    planned_duration_days INTEGER,
    winner_variant  TEXT,
    decision_reason TEXT,
    owner_user_id   UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_experiments_org_status ON experiments (organization_id, status);
CREATE INDEX idx_experiments_flag ON experiments (flag_id);
CREATE INDEX idx_experiments_exclusion ON experiments (mutual_exclusion_group) WHERE mutual_exclusion_group IS NOT NULL;
```

### experiment_variants

```sql
CREATE TABLE experiment_variants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    variant_key     TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    is_control      BOOLEAN NOT NULL DEFAULT false,
    traffic_weight  NUMERIC(5,2) NOT NULL CHECK (traffic_weight BETWEEN 0 AND 100),
    value           JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, variant_key)
);

CREATE INDEX idx_variants_experiment ON experiment_variants (experiment_id);
```

### metrics

```sql
CREATE TABLE metrics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            TEXT NOT NULL,
    description     TEXT,
    metric_type     TEXT NOT NULL CHECK (metric_type IN (
                        'conversion', 'revenue', 'count', 'duration', 'ratio', 'custom'
                    )),
    aggregation     TEXT NOT NULL DEFAULT 'sum' CHECK (aggregation IN (
                        'sum', 'mean', 'count', 'count_distinct', 'percentile', 'ratio'
                    )),
    unit            TEXT,
    higher_is_better BOOLEAN NOT NULL DEFAULT true,
    data_source     TEXT NOT NULL CHECK (data_source IN (
                        'event_collector', 'bigquery', 'snowflake', 'postgres',
                        'redshift', 'databricks', 'clickhouse'
                    )),
    query_config    JSONB NOT NULL,
    -- query_config example (warehouse-native):
    -- {"table": "analytics.conversions", "timestamp_col": "created_at",
    --  "user_id_col": "user_id", "value_col": "revenue_cents",
    --  "where_clause": "event_type = 'purchase'"}
    min_sample_size INTEGER,
    owner_user_id   UUID REFERENCES users(id),
    tags            TEXT[] DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);

CREATE INDEX idx_metrics_org ON metrics (organization_id);
CREATE INDEX idx_metrics_tags ON metrics USING GIN (tags);
```

### experiment_metrics

```sql
CREATE TABLE experiment_metrics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    metric_id       UUID NOT NULL REFERENCES metrics(id),
    role            TEXT NOT NULL CHECK (role IN ('primary', 'secondary', 'guardrail')),
    guardrail_threshold NUMERIC(10,4),
    guardrail_direction TEXT CHECK (guardrail_direction IN ('increase', 'decrease')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, metric_id)
);

CREATE INDEX idx_exp_metrics_experiment ON experiment_metrics (experiment_id);
CREATE INDEX idx_exp_metrics_metric ON experiment_metrics (metric_id);
```

### experiment_results

```sql
CREATE TABLE experiment_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id),
    variant_id      UUID NOT NULL REFERENCES experiment_variants(id),
    metric_id       UUID NOT NULL REFERENCES metrics(id),
    analysis_method TEXT NOT NULL CHECK (analysis_method IN (
                        'bayesian', 'frequentist', 'sequential'
                    )),
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    sample_size     INTEGER NOT NULL,
    control_mean    NUMERIC(18,6),
    variant_mean    NUMERIC(18,6),
    absolute_lift   NUMERIC(18,6),
    relative_lift   NUMERIC(10,6),
    confidence_interval_low  NUMERIC(18,6),
    confidence_interval_high NUMERIC(18,6),
    p_value         NUMERIC(10,8),
    posterior_probability NUMERIC(10,8),
    is_significant  BOOLEAN NOT NULL DEFAULT false,
    srm_p_value     NUMERIC(10,8),
    srm_detected    BOOLEAN NOT NULL DEFAULT false,
    cuped_applied   BOOLEAN NOT NULL DEFAULT false,
    variance_reduction_pct NUMERIC(8,4),
    guardrail_violated BOOLEAN NOT NULL DEFAULT false,
    data_window_start TIMESTAMPTZ NOT NULL,
    data_window_end   TIMESTAMPTZ NOT NULL,
    raw_data        JSONB
);

CREATE INDEX idx_results_experiment ON experiment_results (experiment_id, computed_at DESC);
CREATE INDEX idx_results_metric ON experiment_results (metric_id);
```

---

## Event & Exposure Tables

### exposures

```sql
CREATE TABLE exposures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    experiment_id   UUID NOT NULL,
    variant_key     TEXT NOT NULL,
    user_id         TEXT NOT NULL,
    anonymous_id    TEXT,
    timestamp       TIMESTAMPTZ NOT NULL DEFAULT now(),
    sdk_key_prefix  TEXT,
    sdk_type        TEXT CHECK (sdk_type IN ('server', 'client', 'mobile', 'edge')),
    sdk_version     TEXT,
    trace_id        TEXT,
    consent_status  TEXT CHECK (consent_status IN ('granted', 'denied', 'not_required')),
    attributes      JSONB,
    -- attributes example:
    -- {"country": "US", "plan": "pro", "browser": "chrome", "os": "macos"}
    ce_source       TEXT,
    ce_type         TEXT DEFAULT 'com.abtesting.exposure.v1',
    is_first_exposure BOOLEAN NOT NULL DEFAULT false
) PARTITION BY RANGE (timestamp);

CREATE INDEX idx_exposures_experiment_user ON exposures (experiment_id, user_id);
CREATE INDEX idx_exposures_user ON exposures (user_id, timestamp DESC);
CREATE INDEX idx_exposures_trace ON exposures (trace_id) WHERE trace_id IS NOT NULL;
CREATE INDEX idx_exposures_attributes ON exposures USING GIN (attributes);
```

---

## AI & Audit Tables

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    suggestion_type TEXT NOT NULL CHECK (suggestion_type IN (
                        'experiment_design', 'sample_size_recommendation', 'metric_selection',
                        'result_summary', 'guardrail_alert', 'winner_recommendation',
                        'hypothesis_generation', 'holdout_prediction', 'interaction_warning',
                        'stale_flag_cleanup', 'anomaly_detection', 'natural_language_query'
                    )),
    entity_type     TEXT NOT NULL CHECK (entity_type IN ('experiment', 'flag', 'metric', 'organization')),
    entity_id       UUID NOT NULL,
    suggestion      JSONB NOT NULL,
    confidence      NUMERIC(5,4),
    model_version   TEXT,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'accepted', 'rejected', 'expired'
                    )),
    accepted_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_entity ON ai_suggestions (entity_type, entity_id);
CREATE INDEX idx_ai_org_type ON ai_suggestions (organization_id, suggestion_type);
```

### audit_log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user', 'service_account', 'system', 'ai', 'sdk', 'webhook'
                    )),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    environment_id  UUID,
    diff            JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org_time ON audit_log (organization_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_actor ON audit_log (actor_id) WHERE actor_id IS NOT NULL;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 4 | organizations, users, environments, sdk_keys |
| Feature Flags | 3 | feature_flags, targeting_rules, segments |
| Experimentation | 5 | experiments, experiment_variants, metrics, experiment_metrics, experiment_results |
| Events | 1 | exposures (partitioned by timestamp) |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **15** | |

---

## Key Design Decisions

1. **Flag and experiment are separate entities linked by foreign key** — a feature flag can exist without an experiment (pure rollout), and an experiment always references a flag. This mirrors the GrowthBook/LaunchDarkly pattern where experiments are layered on top of flag infrastructure.

2. **Metrics are reusable across experiments** — the `experiment_metrics` junction table lets the same metric definition serve as primary for one experiment and guardrail for another, matching GrowthBook's shared metric catalogue.

3. **Targeting rules are ordered rows, not embedded JSON** — each rule is a separate row with a `priority` column, enabling SQL-level queries like "which segments are targeted by the most flags?" at the cost of ordered retrieval complexity.

4. **Exposures use CloudEvents-aligned fields** — `ce_source` and `ce_type` align with CloudEvents 1.0 for webhook delivery to external systems without envelope transformation.

5. **W3C Trace Context integration** — `exposures.trace_id` links experiment assignment to distributed traces, enabling correlation in OpenTelemetry-instrumented systems.

6. **Warehouse-native metric sourcing** — `metrics.query_config` stores the SQL/table reference for warehouse-native analysis (BigQuery, Snowflake, etc.), following the GrowthBook/Eppo model of querying the customer's warehouse directly.

7. **Statistical results are append-only with full provenance** — each `experiment_results` row records the analysis method, data window, CUPED application, and SRM check, enabling experiment replay under different statistical assumptions.

8. **Mutual exclusion via group identifier** — `experiments.mutual_exclusion_group` enables cross-experiment interaction detection; the application layer ensures users in the same group are only assigned to one experiment.

9. **Consent-aware exposure logging** — `exposures.consent_status` gates whether the row is created, respecting GDPR/GPC/IAB TCF signals surfaced by the SDK.

10. **Exposures partitioned by timestamp** — high-volume table partitioned by time range for efficient range scans and retention-based partition dropping.
