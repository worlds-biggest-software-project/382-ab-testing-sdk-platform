# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: A/B Testing SDK & Platform · Created: 2026-05-26

## Philosophy

Every change to the experimentation platform — flag creation, targeting rule update, experiment launch, variant assignment, statistical analysis run, winner declaration — is recorded as an immutable event in a single append-only store. The current state of any flag, experiment, or metric is derived by replaying its event stream. Read-optimised materialised views (read models) serve the hot paths: SDK payload delivery, experiment dashboards, and metric results.

This architecture is a natural fit for experimentation platforms because auditability is a core product requirement (LaunchDarkly's audit log and approval workflow are selling points), experiment analysis is inherently temporal ("what was the conversion rate between day 3 and day 7?"), and the ability to replay analyses under different statistical assumptions (experiment replay) becomes trivial when every data point is an event.

The event-sourced model also supports the AI-native angle: an AI agent can subscribe to the event stream to detect anomalies in real time, generate natural-language summaries of experiment lifecycles, and propose new experiments based on historical patterns — all without polling the database.

**Best for:** Platforms where full audit trails, experiment replay, temporal analysis, and real-time AI-driven monitoring are first-class requirements.

**Trade-offs:**
- (+) Complete audit trail by construction — every state change is an event with actor, timestamp, and payload
- (+) Experiment replay: re-analyse historical data under different statistical assumptions by replaying the event stream
- (+) Temporal queries are natural — "what was the flag configuration at 3pm yesterday?" is a stream replay to a timestamp
- (+) AI agents can subscribe to the event stream for real-time anomaly detection and suggestion generation
- (+) Event replay enables deterministic testing of statistical engines
- (-) Read paths require materialised views — more infrastructure to maintain
- (-) Event schema evolution requires careful versioning (new event types vs. schema migration)
- (-) Higher storage requirements due to event accumulation
- (-) Eventual consistency between event writes and read model updates

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Every event in `event_store` follows CloudEvents envelope: `ce_source`, `ce_type`, `ce_specversion`, `ce_time` |
| OpenFeature Specification | Flag state reconstructed from events; SDK payload generated from `rm_flag_payload` read model |
| OpenFeature OFREP | `rm_flag_payload` serves OFREP-compliant evaluation responses |
| OTel Feature Flag Semconv | Exposure events use `feature_flag.key` and `feature_flag.variant` naming conventions |
| W3C Trace Context | Exposure events carry `trace_id` for distributed trace correlation |
| GDPR / GPC | Consent events create auditable consent trail; `rm_flag_payload` respects consent state for exposure logging |
| CUPED / Sequential / Bayesian | Analysis events record method, parameters, and results — enables replay under alternative methods |
| CONSORT 2010 | Experiment lifecycle events (enrollment → allocation → analysis → decision) map to CONSORT flow |
| JSON Schema 2020-12 | Event payloads validated against versioned JSON Schema definitions |
| ISO/IEC 27001 | Immutable event store satisfies ISMS evidence requirements for change tracking |

---

## Infrastructure Tables

### event_store

```sql
CREATE TABLE event_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN (
                        'organization', 'user', 'environment', 'flag', 'segment',
                        'experiment', 'metric', 'exposure_batch', 'analysis',
                        'ai', 'config'
                    )),
    stream_id       UUID NOT NULL,
    sequence_number BIGINT NOT NULL,
    event_type      TEXT NOT NULL,
    event_data      JSONB NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user', 'service_account', 'system', 'ai', 'sdk',
                        'webhook', 'stats_engine', 'scheduler', 'collector'
                    )),
    organization_id UUID NOT NULL,
    environment     TEXT,
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    schema_version  TEXT NOT NULL DEFAULT '1.0',
    correlation_id  UUID,
    trace_id        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_number)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_type, stream_id, sequence_number);
CREATE INDEX idx_events_org_time ON event_store (organization_id, created_at DESC);
CREATE INDEX idx_events_type ON event_store (event_type, created_at DESC);
CREATE INDEX idx_events_correlation ON event_store (correlation_id) WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_events_trace ON event_store (trace_id) WHERE trace_id IS NOT NULL;
```

### stream_snapshots

```sql
CREATE TABLE stream_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    sequence_number BIGINT NOT NULL,
    snapshot_data   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_snapshots_stream ON stream_snapshots (stream_type, stream_id, sequence_number DESC);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Types by Stream

### organization stream
- `organization.created` — name, slug, plan
- `organization.plan_changed` — old_plan, new_plan
- `organization.sso_configured` — provider, issuer_url
- `organization.privacy_policy_set` — consent_default, gpc_honored, tcf_version, retention_days
- `organization.integration_added` — type (slack/warehouse/webhook), config
- `organization.integration_removed` — type, reason

### user stream
- `user.invited` — email, role, invited_by
- `user.activated` — oidc_subject
- `user.role_changed` — old_role, new_role, changed_by
- `user.api_key_created` — key_prefix, scopes
- `user.api_key_revoked` — key_prefix, reason
- `user.deactivated` — reason

### environment stream
- `environment.created` — name, slug, kind
- `environment.approval_required_set` — required (boolean)
- `environment.archived` — reason

### flag stream
- `flag.created` — flag_key, flag_type, default_value, owner
- `flag.targeting_updated` — environment, rules (full targeting state), previous_rules
- `flag.rollout_changed` — environment, old_percentage, new_percentage
- `flag.variants_defined` — variants with keys, values, weights
- `flag.enabled` — environment
- `flag.disabled` — environment
- `flag.stale_detected` — last_evaluated_at, last_modified_at
- `flag.archived` — reason
- `flag.approval_requested` — environment, change_summary, requested_by
- `flag.approval_granted` — environment, approved_by
- `flag.approval_rejected` — environment, rejected_by, reason

### segment stream
- `segment.created` — name, rules
- `segment.rules_updated` — old_rules, new_rules
- `segment.size_estimated` — estimated_size, method
- `segment.archived` — reason

### experiment stream
- `experiment.created` — name, hypothesis, flag_id, owner
- `experiment.variants_configured` — variants with keys, weights, values
- `experiment.traffic_configured` — percentage, segment_id, hash_attribute, seed
- `experiment.analysis_configured` — method, confidence_level, sequential, cuped, mde, target_sample_size
- `experiment.metrics_assigned` — metrics with ids, roles (primary/secondary/guardrail), guardrail thresholds
- `experiment.exclusion_group_set` — group_name
- `experiment.started` — environment, started_by
- `experiment.paused` — reason, paused_by
- `experiment.resumed` — resumed_by
- `experiment.stopped_early` — reason (guardrail_violation/manual/srm_detected), stopped_by
- `experiment.analysis_completed` — analysis_id, results_summary
- `experiment.guardrail_violated` — metric_id, metric_name, threshold, actual_value
- `experiment.srm_detected` — expected_ratio, observed_ratio, p_value
- `experiment.winner_declared` — variant_key, reason, decided_by, ai_summary
- `experiment.archived` — reason

### metric stream
- `metric.created` — name, type, aggregation, source, query_config, higher_is_better
- `metric.query_updated` — old_config, new_config
- `metric.validated` — sample_count, null_rate, validation_status
- `metric.archived` — reason

### exposure_batch stream
- `exposure_batch.ingested` — batch_id, experiment_id, count, time_range, sdk_type
- `exposure_batch.deduplicated` — batch_id, original_count, deduplicated_count
- `exposure_batch.exported` — batch_id, destination (bigquery/snowflake), row_count

### analysis stream
- `analysis.started` — experiment_id, method, data_window, triggered_by (schedule/manual/ai)
- `analysis.data_fetched` — experiment_id, source, row_count, fetch_duration_ms
- `analysis.cuped_applied` — experiment_id, covariate, variance_reduction_pct
- `analysis.results_computed` — experiment_id, per_metric_results (lifts, CIs, p_values, significance)
- `analysis.srm_checked` — experiment_id, p_value, detected
- `analysis.guardrails_evaluated` — experiment_id, per_guardrail_status
- `analysis.completed` — experiment_id, summary, duration_ms
- `analysis.replayed` — experiment_id, original_analysis_id, new_method, new_results

### ai stream
- `ai.experiment_designed` — hypothesis, suggested_metrics, suggested_sample_size, suggested_duration
- `ai.result_summarized` — experiment_id, natural_language_summary, audience (technical/stakeholder)
- `ai.guardrail_alert_generated` — experiment_id, metric_id, severity, recommendation
- `ai.winner_recommended` — experiment_id, variant_key, confidence, reasoning
- `ai.holdout_predicted` — experiment_id, predicted_long_term_impact, prediction_interval
- `ai.interaction_detected` — experiment_ids, overlapping_surfaces, recommendation
- `ai.anomaly_detected` — experiment_id, metric_id, anomaly_type, severity
- `ai.stale_flag_identified` — flag_id, last_evaluated_at, recommendation
- `ai.suggestion_accepted` — suggestion_id, accepted_by
- `ai.suggestion_rejected` — suggestion_id, rejected_by, reason

### config stream
- `config.stats_engine_updated` — default_method, default_confidence, cuped_default
- `config.retention_policy_set` — exposure_retention_days, event_retention_days
- `config.warehouse_connected` — type, project, dataset, validated
- `config.sdk_released` — platform, version, changelog_url, slsa_provenance

---

## Read Models

### rm_flag_payload

Materialised view serving SDK payload fetches — the hot path for every flag evaluation.

```sql
CREATE TABLE rm_flag_payload (
    organization_id UUID NOT NULL,
    environment     TEXT NOT NULL,
    flag_key        TEXT NOT NULL,
    flag_type       TEXT NOT NULL,
    enabled         BOOLEAN NOT NULL,
    default_value   JSONB NOT NULL,
    targeting_rules JSONB NOT NULL,
    variants        JSONB,
    experiment_id   UUID,
    experiment_status TEXT,
    traffic_config  JSONB,
    last_modified_at TIMESTAMPTZ NOT NULL,
    payload_version BIGINT NOT NULL,
    PRIMARY KEY (organization_id, environment, flag_key)
);

CREATE INDEX idx_payload_org_env ON rm_flag_payload (organization_id, environment);
```

### rm_experiment_dashboard

Materialised view powering the experiment list and detail pages.

```sql
CREATE TABLE rm_experiment_dashboard (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    name            TEXT NOT NULL,
    hypothesis      TEXT,
    flag_key        TEXT NOT NULL,
    status          TEXT NOT NULL,
    analysis_method TEXT NOT NULL,
    variants        JSONB NOT NULL,
    metrics         JSONB NOT NULL,
    traffic_config  JSONB NOT NULL,
    current_results JSONB,
    -- current_results example:
    -- {"computed_at": "2026-05-20T...", "total_exposures": 48320,
    --  "srm": {"detected": false, "p_value": 0.87},
    --  "primary_metric": {"name": "Conversion", "control_mean": 0.032,
    --    "treatment_lift": 0.188, "p_value": 0.008, "significant": true},
    --  "guardrail_status": "all_clear",
    --  "days_running": 19, "estimated_days_remaining": 2}
    winner          JSONB,
    guardrail_violations JSONB DEFAULT '[]'::jsonb,
    srm_detected    BOOLEAN NOT NULL DEFAULT false,
    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    owner_name      TEXT,
    last_analysis_at TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_dashboard_org_status ON rm_experiment_dashboard (organization_id, status);
```

### rm_metric_results

Materialised view of per-metric statistical results across all experiments — enables metric-centric queries.

```sql
CREATE TABLE rm_metric_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    experiment_id   UUID NOT NULL,
    experiment_name TEXT NOT NULL,
    metric_id       UUID NOT NULL,
    metric_name     TEXT NOT NULL,
    metric_role     TEXT NOT NULL,
    analysis_method TEXT NOT NULL,
    computed_at     TIMESTAMPTZ NOT NULL,
    data_window_start TIMESTAMPTZ NOT NULL,
    data_window_end   TIMESTAMPTZ NOT NULL,
    sample_size     INTEGER NOT NULL,
    variants        JSONB NOT NULL,
    -- variants example:
    -- [{"key": "control", "mean": 0.032, "sample_size": 24100},
    --  {"key": "treatment", "mean": 0.038, "sample_size": 24220,
    --   "lift": 0.188, "ci_low": 0.04, "ci_high": 0.33,
    --   "p_value": 0.008, "significant": true}]
    cuped_applied   BOOLEAN NOT NULL DEFAULT false,
    variance_reduction_pct NUMERIC(8,4),
    srm_p_value     NUMERIC(10,8),
    guardrail_violated BOOLEAN NOT NULL DEFAULT false,
    is_latest       BOOLEAN NOT NULL DEFAULT true,
    source_event_id UUID NOT NULL
);

CREATE INDEX idx_metric_results_exp ON rm_metric_results (experiment_id, computed_at DESC);
CREATE INDEX idx_metric_results_metric ON rm_metric_results (metric_id, computed_at DESC);
CREATE INDEX idx_metric_results_org ON rm_metric_results (organization_id, is_latest) WHERE is_latest = true;
```

### rm_exposure_analytics

Materialised view of exposure volume and assignment quality metrics — powers the exposure monitoring dashboard.

```sql
CREATE TABLE rm_exposure_analytics (
    organization_id UUID NOT NULL,
    experiment_id   UUID NOT NULL,
    time_bucket     TIMESTAMPTZ NOT NULL,
    bucket_size     TEXT NOT NULL DEFAULT '1h' CHECK (bucket_size IN ('1m', '5m', '1h', '6h', '1d')),
    total_exposures BIGINT NOT NULL DEFAULT 0,
    unique_users    BIGINT NOT NULL DEFAULT 0,
    first_exposures BIGINT NOT NULL DEFAULT 0,
    per_variant     JSONB NOT NULL,
    -- per_variant example:
    -- {"control": {"exposures": 12050, "unique_users": 11800},
    --  "treatment": {"exposures": 12110, "unique_users": 11900}}
    per_sdk_type    JSONB NOT NULL,
    -- per_sdk_type example:
    -- {"server": 18200, "client": 4800, "edge": 1160}
    srm_running     JSONB,
    -- srm_running example:
    -- {"expected_ratio": 0.5, "observed_ratio": 0.497, "p_value": 0.72, "detected": false}
    consent_granted_pct NUMERIC(5,2),
    PRIMARY KEY (organization_id, experiment_id, time_bucket, bucket_size)
);

CREATE INDEX idx_exposure_analytics_time ON rm_exposure_analytics (experiment_id, time_bucket DESC);
```

### rm_audit_timeline

Materialised view of human-readable audit events for the audit log UI.

```sql
CREATE TABLE rm_audit_timeline (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    timestamp       TIMESTAMPTZ NOT NULL,
    actor_name      TEXT NOT NULL,
    actor_type      TEXT NOT NULL,
    action_summary  TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    entity_name     TEXT,
    environment     TEXT,
    diff_summary    JSONB,
    -- diff_summary example:
    -- {"field": "targeting_rules", "environment": "production",
    --  "change": "Rollout increased from 25% to 50%"}
    approval_status TEXT CHECK (approval_status IN ('requested', 'approved', 'rejected')),
    source_event_id UUID NOT NULL
);

CREATE INDEX idx_audit_org_time ON rm_audit_timeline (organization_id, timestamp DESC);
CREATE INDEX idx_audit_entity ON rm_audit_timeline (entity_type, entity_id, timestamp DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_flag_payload, rm_experiment_dashboard, rm_metric_results, rm_exposure_analytics, rm_audit_timeline |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Single event store for all platform state** — unlike the distributed tracing project (381) which used a dual store, experimentation has a single domain where all events share the same organisational context. Flag changes, experiment lifecycle, analysis results, and AI suggestions all live in one partitioned store.

2. **Exposures are events, not a separate table** — exposure ingestion produces `exposure_batch.ingested` events. The `rm_exposure_analytics` read model aggregates these into time-bucketed counters. Raw exposures can be exported to the customer's warehouse via `exposure_batch.exported` events.

3. **Analysis results are events with full provenance** — each `analysis.results_computed` event records the method, data window, CUPED application, and per-metric results. Experiment replay is a new `analysis.replayed` event that references the original analysis and applies a different method.

4. **Flag payload read model is the SDK hot path** — `rm_flag_payload` is a denormalised, pre-computed view of the current flag state per environment. SDK payload fetches hit this single table with a primary-key lookup, achieving sub-millisecond response times.

5. **Approval workflow as events** — `flag.approval_requested` → `flag.approval_granted`/`flag.approval_rejected` creates an auditable approval chain. The flag state only updates after `approval_granted`, enforced by the projection logic.

6. **Statistical engine is a stream consumer** — the stats engine subscribes to `exposure_batch.ingested` events and emits `analysis.started` → `analysis.results_computed` events. Swapping statistical methods (Bayesian ↔ frequentist ↔ sequential) is a projector configuration change, not a schema migration.

7. **AI as a first-class event producer** — AI suggestions, anomaly detections, and natural-language summaries are events in the `ai` stream, creating a full audit trail of AI recommendations and whether they were accepted or rejected.

8. **SRM detection as an event** — `experiment.srm_detected` is a separate event from the analysis results, allowing immediate alerting independent of the full analysis pipeline.

9. **Guardrail violations trigger independent events** — `experiment.guardrail_violated` events can trigger automated experiment stopping (via `experiment.stopped_early`) or AI-generated alerts, supporting the automated guardrail monitoring use case.

10. **Event schema versioning** — `schema_version` on every event enables forward-compatible evolution. New event types are added without migrating existing data; projectors handle version-specific parsing.
