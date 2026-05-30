# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: A/B Testing SDK & Platform · Created: 2026-05-26

## Philosophy

This model consolidates the experimentation domain into fewer tables by embedding variable-structure data — targeting rules, variant definitions, metric configurations, and statistical results — into JSONB columns on their parent entities. The relational backbone handles identity, tenancy, and high-volume exposure logging, while JSONB handles the schema-flexible parts that vary by analysis method, data source, and deployment context.

This mirrors the Statsig approach where a single experiment object contains its variants, metrics, and results as nested properties rather than separate API resources. It also reflects how OpenFeature evaluation contexts are free-form key-value maps — the targeting conditions and user attributes are inherently schema-flexible and resist rigid column definitions.

The hybrid approach is particularly well-suited for experimentation platforms because the shape of an experiment varies significantly: a Bayesian experiment needs priors and credible intervals, a sequential test needs spending functions and interim analyses, and CUPED needs covariate configuration. Embedding these in JSONB avoids a proliferation of nullable columns or method-specific tables.

**Best for:** Rapid iteration and MVP development where experiment configuration varies by statistical method, targeting complexity, and warehouse integration — and where fewer tables accelerate development velocity.

**Trade-offs:**
- (+) 6 tables instead of 15 — dramatically simpler migrations, fewer JOINs, faster development
- (+) Adding new experiment types, metric sources, or targeting operators requires no schema migration
- (+) Each experiment is a self-contained document — easy to serialize for SDK payload delivery
- (+) JSONB containment queries (`@>`) enable flexible attribute-based search
- (-) No foreign-key enforcement between embedded entities (variants, metrics, results)
- (-) Reporting queries on nested JSONB fields are slower than indexed relational columns
- (-) Schema validation must happen at the application layer or via JSON Schema constraints
- (-) Harder to answer cross-entity aggregate queries ("most-used metrics across all experiments")

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenFeature Specification | Entire flag evaluation context (targeting rules, rollout, default value) stored as a single JSONB document per flag — matches the SDK's single-payload-fetch model |
| OpenFeature OFREP | Flag document served directly as OFREP response body with minimal transformation |
| CloudEvents 1.0 | `exposures` table includes ce_ fields for webhook-compatible event delivery |
| OTel Feature Flag Semconv | `flag_key` and variant from `flags.variants_json` map to OTel semantic attributes |
| W3C Trace Context / Baggage | `exposures.trace_id` for span correlation; experiment assignment carried via Baggage |
| GDPR / GPC / IAB TCF | `exposures.consent_status` gates logging; `organizations.privacy_json` configures default consent behaviour |
| JSON Schema 2020-12 | JSONB columns validated against published JSON Schema definitions at application layer |
| CUPED / Sequential / Bayesian | Method-specific configuration and results embedded in `experiments.analysis_config` and `experiments.results_json` |
| CONSORT 2010 | `experiments.results_json` structure follows CONSORT reporting flow: enrollment → allocation → follow-up → analysis |

---

## Tables

### organizations

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'enterprise', 'self_hosted')),

    environments_json JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- environments_json example:
    -- [{"slug": "development", "kind": "development", "require_approval": false},
    --  {"slug": "staging", "kind": "staging", "require_approval": false},
    --  {"slug": "production", "kind": "production", "require_approval": true}]

    users_json      JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- users_json example:
    -- [{"id": "uuid", "email": "alice@co.com", "name": "Alice", "role": "admin",
    --   "oidc_subject": "google|123", "scopes": ["flags:write", "experiments:write"]}]

    sdk_keys_json   JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- sdk_keys_json example:
    -- [{"id": "uuid", "environment": "production", "key_type": "server",
    --   "key_prefix": "sk_prod_", "key_hash": "sha256...", "is_active": true,
    --   "sdk_version": "1.2.3", "last_used_at": "2026-05-01T..."}]

    privacy_json    JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- privacy_json example:
    -- {"default_consent": "opt_out", "gpc_honored": true, "tcf_version": "2.2",
    --  "data_retention_days": 90, "pii_hashing": "sha256",
    --  "gdpr_regions": ["EU", "UK", "CH"]}

    integrations_json JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- integrations_json example:
    -- {"sso": {"provider": "okta", "issuer_url": "https://..."},
    --  "slack": {"webhook_url": "https://...", "channels": {"alerts": "#experiments"}},
    --  "warehouse": {"type": "bigquery", "project_id": "my-project",
    --    "dataset": "analytics", "credentials_ref": "vault://..."},
    --  "webhooks": [{"url": "https://...", "events": ["experiment.completed"]}]}

    segments_json   JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- segments_json example:
    -- [{"id": "uuid", "name": "Enterprise Users", "rules": [
    --    {"attribute": "plan", "operator": "in", "values": ["enterprise"]}],
    --   "estimated_size": 5200}]

    metrics_json    JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- metrics_json example:
    -- [{"id": "uuid", "name": "Purchase Conversion", "type": "conversion",
    --   "aggregation": "count_distinct", "higher_is_better": true, "unit": "users",
    --   "source": "bigquery", "query": {"table": "analytics.purchases",
    --     "user_id_col": "user_id", "timestamp_col": "created_at",
    --     "where": "status = 'completed'"},
    --   "tags": ["revenue", "core"]}]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_org_slug ON organizations (slug);
CREATE INDEX idx_org_segments ON organizations USING GIN (segments_json);
CREATE INDEX idx_org_metrics ON organizations USING GIN (metrics_json);
```

### feature_flags

```sql
CREATE TABLE feature_flags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    flag_key        TEXT NOT NULL,
    name            TEXT NOT NULL,
    flag_type       TEXT NOT NULL DEFAULT 'boolean' CHECK (flag_type IN (
                        'boolean', 'string', 'number', 'json'
                    )),
    status          TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                        'draft', 'active', 'archived', 'stale'
                    )),
    tags            TEXT[] DEFAULT '{}',

    default_value   JSONB NOT NULL DEFAULT 'false'::jsonb,

    targeting_json  JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- targeting_json example:
    -- {"production": {
    --    "enabled": true,
    --    "rules": [
    --      {"priority": 0, "name": "Beta Users", "segment_id": "uuid",
    --       "conditions": [{"attribute": "beta", "operator": "eq", "values": [true]}],
    --       "rollout_percentage": 100, "serve": true},
    --      {"priority": 1, "name": "Gradual Rollout",
    --       "conditions": [],
    --       "rollout_percentage": 25, "serve": true}
    --    ],
    --    "default": false
    --  },
    --  "staging": {"enabled": true, "rules": [], "default": true}}

    variants_json   JSONB,
    -- variants_json example (for multivariate flags):
    -- [{"key": "control", "value": {"color": "blue"}, "weight": 50},
    --  {"key": "treatment_a", "value": {"color": "green"}, "weight": 25},
    --  {"key": "treatment_b", "value": {"color": "red"}, "weight": 25}]

    stale_detected_at TIMESTAMPTZ,
    owner_user_id   UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, flag_key)
);

CREATE INDEX idx_flags_org_status ON feature_flags (organization_id, status);
CREATE INDEX idx_flags_tags ON feature_flags USING GIN (tags);
CREATE INDEX idx_flags_targeting ON feature_flags USING GIN (targeting_json);
```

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
    mutual_exclusion_group TEXT,
    owner_user_id   UUID,

    variants_json   JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- variants_json example:
    -- [{"key": "control", "name": "Control", "is_control": true, "weight": 50,
    --   "value": false, "description": "Current experience"},
    --  {"key": "treatment", "name": "New Checkout", "is_control": false, "weight": 50,
    --   "value": true, "description": "Redesigned checkout flow"}]

    traffic_config  JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- traffic_config example:
    -- {"percentage": 80, "segment_id": "uuid",
    --  "hash_attribute": "user_id", "seed": "exp_checkout_v2"}

    analysis_config JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- analysis_config example (frequentist + CUPED):
    -- {"method": "frequentist", "confidence_level": 0.95,
    --  "sequential": true, "spending_function": "obrien_fleming",
    --  "cuped": {"enabled": true, "covariate": "pre_period_revenue",
    --    "lookback_days": 14},
    --  "target_sample_size": 50000,
    --  "minimum_detectable_effect": 0.02,
    --  "planned_duration_days": 21}
    -- analysis_config example (bayesian):
    -- {"method": "bayesian", "prior": {"type": "normal", "mean": 0, "variance": 1},
    --  "rope": [-0.001, 0.001], "credible_interval": 0.95,
    --  "decision_threshold": 0.95}

    metrics_json    JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- metrics_json example:
    -- [{"metric_id": "uuid", "name": "Purchase Conversion", "role": "primary"},
    --  {"metric_id": "uuid", "name": "Revenue Per User", "role": "secondary"},
    --  {"metric_id": "uuid", "name": "Page Load P95", "role": "guardrail",
    --   "threshold": 2000, "direction": "decrease"}]

    results_json    JSONB,
    -- results_json example:
    -- {"last_computed_at": "2026-05-20T...", "total_exposures": 48320,
    --  "srm": {"p_value": 0.87, "detected": false},
    --  "metrics": [
    --    {"metric_id": "uuid", "name": "Purchase Conversion",
    --     "variants": [
    --       {"key": "control", "sample_size": 24100, "mean": 0.032},
    --       {"key": "treatment", "sample_size": 24220, "mean": 0.038,
    --        "lift": 0.1875, "ci_low": 0.04, "ci_high": 0.33,
    --        "p_value": 0.008, "is_significant": true,
    --        "cuped_variance_reduction": 0.32}
    --     ]}
    --  ],
    --  "guardrails": [
    --    {"metric_id": "uuid", "name": "Page Load P95",
    --     "violated": false, "current_value": 1850}
    --  ]}

    winner_json     JSONB,
    -- winner_json example:
    -- {"variant_key": "treatment", "decided_at": "2026-05-22T...",
    --  "decided_by": "uuid", "reason": "Primary metric significant at p=0.008",
    --  "ai_summary": "Treatment increased purchase conversion by 18.8%..."}

    schedule_json   JSONB,
    -- schedule_json example:
    -- {"started_at": "2026-05-01T...", "ended_at": "2026-05-22T...",
    --  "interim_analyses": ["2026-05-08T...", "2026-05-15T..."],
    --  "auto_stop_on_significance": false, "auto_stop_on_guardrail": true}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_exp_org_status ON experiments (organization_id, status);
CREATE INDEX idx_exp_flag ON experiments (flag_id);
CREATE INDEX idx_exp_exclusion ON experiments (mutual_exclusion_group) WHERE mutual_exclusion_group IS NOT NULL;
CREATE INDEX idx_exp_metrics ON experiments USING GIN (metrics_json);
```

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
    sdk_type        TEXT CHECK (sdk_type IN ('server', 'client', 'mobile', 'edge')),
    sdk_version     TEXT,
    trace_id        TEXT,
    consent_status  TEXT CHECK (consent_status IN ('granted', 'denied', 'not_required')),
    attributes      JSONB,
    ce_source       TEXT,
    ce_type         TEXT DEFAULT 'com.abtesting.exposure.v1',
    is_first_exposure BOOLEAN NOT NULL DEFAULT false
) PARTITION BY RANGE (timestamp);

CREATE INDEX idx_exp_user ON exposures (experiment_id, user_id);
CREATE INDEX idx_exp_trace ON exposures (trace_id) WHERE trace_id IS NOT NULL;
CREATE INDEX idx_exp_attributes ON exposures USING GIN (attributes);
```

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
    accepted_by     UUID,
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
    environment     TEXT,
    diff            JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org_time ON audit_log (organization_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
```

---

## Example Queries

### SDK payload fetch (single query for all flags in an environment)

```sql
SELECT flag_key, flag_type, default_value,
       targeting_json->>'production' AS targeting,
       variants_json
FROM feature_flags
WHERE organization_id = $1
  AND status = 'active';
```

### Find experiments using a specific metric as guardrail

```sql
SELECT id, name, status
FROM experiments
WHERE organization_id = $1
  AND metrics_json @> '[{"metric_id": "metric-uuid-here", "role": "guardrail"}]';
```

### Get full experiment with results (no JOINs)

```sql
SELECT name, hypothesis, status,
       variants_json, analysis_config, metrics_json,
       results_json, winner_json
FROM experiments
WHERE id = $1;
```

### Cross-experiment metric usage report

```sql
SELECT m.value->>'name' AS metric_name,
       m.value->>'role' AS role,
       COUNT(*) AS experiment_count
FROM experiments,
     jsonb_array_elements(metrics_json) AS m(value)
WHERE organization_id = $1
GROUP BY m.value->>'name', m.value->>'role'
ORDER BY experiment_count DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 1 | organizations (embeds users, environments, sdk_keys, segments, metrics) |
| Feature Flags | 1 | feature_flags (embeds targeting rules, variants per environment) |
| Experimentation | 1 | experiments (embeds variants, metrics, analysis config, results, winner) |
| Events | 1 | exposures (partitioned by timestamp) |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **6** | |

---

## Key Design Decisions

1. **Experiments are self-contained documents** — variants, metrics, analysis config, and results all live on the experiment row. This means the SDK payload and the API response for a single experiment require zero JOINs, matching the Statsig/Eppo single-object API model.

2. **Metrics catalogue embedded on organization** — `organizations.metrics_json` stores the shared metric library. Experiments reference metrics by ID within `metrics_json`. This trades cross-entity foreign-key integrity for simplicity — the application layer validates metric references.

3. **Targeting rules are per-environment JSON** — `feature_flags.targeting_json` is keyed by environment slug, so the entire evaluation context for an SDK is a single column read. This directly maps to GrowthBook's SDK payload format.

4. **Exposures remain relational** — despite the JSONB-heavy approach elsewhere, exposures are high-volume append-only data best served by partitioned relational tables with indexed columns for efficient range scans and warehouse export.

5. **Results are append-only within JSONB** — each `results_json` update captures the full snapshot at that analysis point. Historical results can be preserved by adding a `results_history` array or by relying on the audit log's diff.

6. **Segments and metrics on organization enables cross-flag reuse** — rather than duplicating segment definitions per flag, they live in the org-level catalogue and are referenced by ID in targeting rules.

7. **Analysis config is method-polymorphic** — the JSONB structure changes shape based on whether the experiment uses Bayesian, frequentist, or sequential analysis, avoiding method-specific nullable columns.

8. **Guardrail thresholds embedded with metric references** — each metric entry in `experiments.metrics_json` carries its own guardrail threshold and direction, keeping the enforcement logic self-contained.
