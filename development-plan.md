# A/B Testing SDK & Platform — Phased Development Plan

> Project: 382-ab-testing-sdk-platform · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and `data-model-suggestion-1.md` (Entity-Centric Normalized Relational, 15 tables) into a concrete, phased build. The core thesis from the research: combine **warehouse-native statistical rigour** (GrowthBook/Eppo) with **polished managed UX and local-evaluation SDKs** (Statsig/LaunchDarkly) under a permissive open-source licence, with **OpenFeature/OFREP conformance** as the primary interoperability bet and an **MCP server** as the AI-native differentiator.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Control-plane language | **Python 3.12** | The product's centre of gravity is statistics (SPRT/mSPRT, CUPED, Bayesian conjugate priors) and warehouse SQL generation — both best served by NumPy/SciPy/pandas. AI features (hypothesis generation, NL summaries) are also Python-first via the Anthropic SDK. |
| Control-plane API framework | **FastAPI** | Native OpenAPI 3.1 generation (a stated standard), Pydantic v2 validation aligning with JSON Schema 2020-12, async for warehouse/LLM I/O, and trivial OFREP HTTP endpoint implementation. |
| Edge / evaluation-plane language | **TypeScript (Node 20 + Web-standard fetch)** | Evaluation must run in browsers, Node, and edge runtimes (Cloudflare Workers, Fastly Compute, Lambda@Edge). A single TS evaluation core compiles to all three; it is also the JS/TS browser SDK. |
| Primary database | **PostgreSQL 16** | Data model 1 requires referential integrity, `JSONB` targeting rules, `GIN` indexes, table partitioning (exposures, audit_log), and `INET`/`UUID` types — all first-class in Postgres. Self-hostable, the project's deployment requirement. |
| Migrations | **Alembic** | Standard for SQLAlchemy; the 15-table normalized model needs disciplined, reviewable migrations. |
| ORM / query layer | **SQLAlchemy 2.0 (async)** | Async sessions match FastAPI; Core layer used for high-volume exposure inserts and warehouse SQL generation. |
| Task queue | **Celery + Redis** | Statistical analysis runs, warehouse metric queries, guardrail checks, and webhook delivery are async/long-running and must not block the API. Redis doubles as the SDK-payload cache. |
| Exposure ingestion buffer | **Redis Streams → batch flush to Postgres/warehouse** | Exposure volume is high; a stream buffer with batched COPY inserts protects the primary DB. |
| Warehouse connectors | **SQLAlchemy + vendor drivers** (`google-cloud-bigquery`, `snowflake-connector-python`, `psycopg`) | Warehouse-native analysis (the structural market shift per standards.md) queries customer warehouses directly rather than duplicating a pipeline. |
| Statistics engine | **SciPy + NumPy + a hand-rolled mSPRT/CUPED module** | No off-the-shelf library covers always-valid inference + CUPED + Bayesian conjugate priors + SRM together; the methods are published academic techniques (no IP risk per features.md legal summary). |
| Frontend | **Next.js 15 (App Router) + TypeScript + shadcn/ui + Tailwind** | Management UI is a dashboard-heavy SPA-with-SSR; shadcn gives polished components fast (the "managed UX" differentiator). Recharts for significance curves. |
| Auth (UI) | **OpenID Connect (Authlib)** | SSO into management UI per standards.md; supports Google/Okta/Azure AD as in `organizations.sso_provider`. |
| Auth (API/SDK) | **Hashed API keys + JWT** | `sdk_keys`/`users.api_key_hash` per the data model; JWT (RFC 7519) for signed targeting context. |
| AI provider | **Anthropic Claude (claude-api skill patterns, prompt caching)** | Experiment design, NL summaries, guardrail reasoning, hypothesis generation per the AI-Augmentation candidates. |
| MCP server | **`mcp` Python SDK** | First-party MCP server (green-field per standards.md) exposing `list_experiments`, `propose_experiment`, etc. |
| Containerisation | **Docker + docker-compose** | Self-hostable stack: api, worker, postgres, redis, frontend. |
| Telemetry | **OpenTelemetry SDK (Python + JS)** | Standards.md requires OTel feature-flag semantic conventions and W3C Trace Context on exposures. |
| Python tooling | **uv, ruff, mypy, pytest** | Fast installs, lint+format, strict typing, standard test runner. |
| JS/TS tooling | **pnpm, tsup, vitest, eslint, prettier** | Monorepo SDK builds, fast unit tests. |
| Monorepo layout | **uv workspace (Python) + pnpm workspace (JS)** | Control plane and SDKs co-located but independently buildable. |

### Project Structure

```
ab-testing-sdk-platform/
├── README.md
├── docker-compose.yml
├── docker-compose.prod.yml
├── Makefile
├── .github/workflows/            # CI: lint, test, SLSA provenance, sigstore signing
│
├── control-plane/                # Python / FastAPI management + analysis plane
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── alembic.ini
│   ├── Dockerfile
│   ├── migrations/               # Alembic versions
│   ├── src/abp/
│   │   ├── main.py               # FastAPI app factory
│   │   ├── config.py             # Pydantic Settings (env vars)
│   │   ├── db.py                 # async engine, session
│   │   ├── models/               # SQLAlchemy ORM (one module per data-model table)
│   │   ├── schemas/              # Pydantic request/response (OpenAPI)
│   │   ├── api/
│   │   │   ├── deps.py           # auth, tenancy, RBAC dependencies
│   │   │   ├── flags.py
│   │   │   ├── experiments.py
│   │   │   ├── metrics.py
│   │   │   ├── segments.py
│   │   │   ├── results.py
│   │   │   ├── exposures.py      # ingestion endpoint
│   │   │   ├── ofrep.py          # OpenFeature Remote Evaluation Protocol
│   │   │   ├── sdk_config.py     # SDK payload bundle endpoint
│   │   │   ├── admin.py          # orgs, users, sdk_keys, environments
│   │   │   └── ai.py             # AI suggestion endpoints
│   │   ├── eval/                 # server-side evaluation logic (shared semantics w/ TS core)
│   │   ├── stats/                # frequentist, bayesian, sequential, cuped, srm
│   │   ├── warehouse/            # connectors + SQL generation
│   │   ├── ingestion/            # exposure stream consumer, batch flush
│   │   ├── ai/                   # Anthropic client, prompts, suggestion service
│   │   ├── mcp/                  # MCP server
│   │   ├── audit/                # audit log + approval workflow
│   │   ├── tasks/                # Celery tasks
│   │   └── security/             # key hashing, JWT, consent/privacy gates
│   └── tests/
│       ├── unit/
│       ├── integration/
│       └── fixtures/
│
├── packages/                     # pnpm workspace — TypeScript SDKs
│   ├── eval-core/                # framework-agnostic local-evaluation engine (shared)
│   ├── sdk-js/                   # browser JS/TS SDK + OpenFeature provider
│   ├── sdk-react/                # React hooks wrapper
│   ├── sdk-node/                 # Node server SDK + OpenFeature provider
│   ├── sdk-edge/                 # Cloudflare/Fastly/Lambda@Edge adapters
│   └── openfeature-provider/     # shared OpenFeature provider implementation
│
├── sdks-native/
│   ├── python/                   # PyPI: abp-sdk (local eval + OpenFeature provider)
│   ├── swift/                    # iOS SDK (SwiftPM)
│   └── kotlin/                   # Android SDK (Maven)
│
├── frontend/                     # Next.js management UI
│   ├── package.json
│   ├── app/
│   ├── components/
│   └── lib/
│
└── docs/
    ├── methods.md                # transparent statistical methods doc (CONSORT-style)
    ├── openapi.json              # generated
    └── asyncapi.yaml             # streaming channels
```

---

## Phase 1: Foundation — Schema, Tenancy, Auth, App Skeleton

### Purpose
Establish the control-plane skeleton: the full PostgreSQL schema from data-model-suggestion-1, multi-tenant isolation, authentication for both humans (OIDC/API keys) and machines (SDK keys), and a runnable FastAPI app with OpenAPI generation. After this phase every later phase has a database, a request lifecycle, and an auth boundary to build on.

### Tasks

#### 1.1 — Database schema & migrations

**What**: Implement all 15 tables from data-model-suggestion-1 as SQLAlchemy models with an initial Alembic migration.

**Design**:
Translate the DDL verbatim. Group models by category (core, flags, experiments, events, ai/audit). Use Postgres-native types.

```python
# models/experiment.py (representative)
class ExperimentStatus(str, enum.Enum):
    DRAFT = "draft"; RUNNING = "running"; PAUSED = "paused"
    COMPLETED = "completed"; ARCHIVED = "archived"; STOPPED_EARLY = "stopped_early"

class AnalysisMethod(str, enum.Enum):
    BAYESIAN = "bayesian"; FREQUENTIST = "frequentist"; SEQUENTIAL = "sequential"

class Experiment(Base):
    __tablename__ = "experiments"
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    organization_id: Mapped[UUID] = mapped_column(ForeignKey("organizations.id"), index=True)
    flag_id: Mapped[UUID] = mapped_column(ForeignKey("feature_flags.id"))
    name: Mapped[str]
    hypothesis: Mapped[str | None]
    status: Mapped[ExperimentStatus] = mapped_column(default=ExperimentStatus.DRAFT)
    analysis_method: Mapped[AnalysisMethod] = mapped_column(default=AnalysisMethod.FREQUENTIST)
    traffic_percentage: Mapped[Decimal] = mapped_column(Numeric(5, 2), default=Decimal("100.00"))
    target_sample_size: Mapped[int | None]
    minimum_detectable_effect: Mapped[Decimal | None] = mapped_column(Numeric(8, 4))
    confidence_level: Mapped[Decimal] = mapped_column(Numeric(5, 4), default=Decimal("0.9500"))
    use_cuped: Mapped[bool] = mapped_column(default=False)
    cuped_covariate: Mapped[str | None]
    mutual_exclusion_group: Mapped[str | None] = mapped_column(index=True)
    started_at: Mapped[datetime | None]; ended_at: Mapped[datetime | None]
    planned_duration_days: Mapped[int | None]
    winner_variant: Mapped[str | None]; decision_reason: Mapped[str | None]
    owner_user_id: Mapped[UUID | None] = mapped_column(ForeignKey("users.id"))
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())
```

- `exposures` and `audit_log` are `PARTITION BY RANGE` — create a parent table plus a default partition and a monthly-partition creation helper in migrations (Alembic `op.execute` with raw DDL since SQLAlchemy lacks declarative partitioning).
- All `CHECK` constraints from the DDL are reproduced as `CheckConstraint` on the model.
- GIN indexes (`tags`, `attributes`) created via `op.create_index(postgresql_using="gin")`.

**Testing**:
- `Integration (real PG): alembic upgrade head → all 15 tables exist, expected indexes present` (query `pg_indexes`).
- `Integration (real PG): alembic downgrade base then upgrade head → idempotent, no errors`.
- `Unit: insert experiment with confidence_level = 1.5 → IntegrityError (CHECK 0..1 implied via 5,4 + app validation)`.
- `Integration: insert targeting_rule referencing nonexistent flag → ForeignKeyViolation`.
- `Integration: insert exposure with timestamp → lands in correct monthly partition`.

#### 1.2 — Config, DB session, app factory

**What**: Pydantic `Settings`, async engine/session, and a FastAPI app factory mounting routers and OpenAPI metadata.

**Design**:
```python
# config.py
class Settings(BaseSettings):
    database_url: str
    redis_url: str = "redis://localhost:6379/0"
    jwt_secret: str
    oidc_issuer: str | None = None
    anthropic_api_key: str | None = None
    environment: Literal["development", "staging", "production"] = "development"
    model_config = SettingsConfigDict(env_prefix="ABP_")
```
`create_app()` sets `title="A/B Testing Platform API"`, `version`, OpenAPI 3.1 (`openapi_version="3.1.0"`), registers exception handlers returning RFC-9457 problem+json, and mounts routers. A `/healthz` endpoint checks DB + Redis.

**Testing**:
- `Unit: Settings loads from env with ABP_ prefix; missing database_url → ValidationError`.
- `Integration: GET /healthz with DB+Redis up → 200 {"db":"ok","redis":"ok"}`.
- `Unit: GET /openapi.json → valid OpenAPI 3.1 document (validate against spec schema)`.

#### 1.3 — Authentication & multi-tenancy

**What**: Three auth schemes — OIDC bearer (UI users), platform API keys (`users.api_key_hash`), and SDK keys (`sdk_keys.key_hash`) — plus a tenancy dependency that scopes every query to `organization_id`.

**Design**:
- Key format: `abp_{type}_{env}_{random32}` where type ∈ {sk(server), ck(client), mk(mobile), ek(edge), pk(platform)}. Store `key_prefix` (first 12 chars, indexed) + `key_hash` (argon2id of full key).
- `get_current_principal()` dependency resolves any of the three schemes into a `Principal{org_id, actor_type, actor_id, scopes, environment_id?}`.
- `require_scope("flags:write")` dependency enforces RBAC from `users.role` → scope mapping. Role→scope table:

| role | scopes |
|------|--------|
| owner/admin | `*` |
| experimenter | `flags:*`, `experiments:*`, `metrics:read` |
| analyst | `*:read`, `results:read` |
| viewer | `*:read` |
| service_account | per `users.scopes[]` |

- Tenancy: a SQLAlchemy session-level event sets `app.current_org` GUC; all repository queries filter on `organization_id == principal.org_id`. Cross-tenant access → 404 (not 403, to avoid leaking existence).

**Testing**:
- `Unit: hash_key/verify_key round-trips; tampered key → verify False`.
- `Integration (mocked OIDC): valid bearer → Principal with org from oidc_subject`.
- `Integration: SDK key with ck prefix on a server-only endpoint → 403`.
- `Integration: experimenter calls DELETE /metrics/{id} (needs metrics:write) → 403`.
- `Integration: org A token requests org B's flag → 404`.

### Definition of Done
Schema migrates cleanly up/down; app boots in docker-compose; OpenAPI validates; all three auth schemes resolve principals; tenancy isolation enforced; ruff+mypy+pytest green.

---

## Phase 2: Feature Flag Management & Evaluation Semantics

### Purpose
Build the flag CRUD surface and — critically — the canonical evaluation algorithm (targeting rules, segments, percentage rollout, bucketing) that every SDK and the OFREP endpoint must reproduce bit-for-bit. This is the heart of the "no flicker, local evaluation" promise. Defining deterministic bucketing here, once, prevents drift across runtimes.

### Tasks

#### 2.1 — Flag, segment & targeting-rule CRUD

**What**: REST resources for `feature_flags`, `segments`, `targeting_rules` with environment scoping.

**Design**:
Endpoints (OpenAPI 3.1, all under `/v1`):
```
POST   /flags                      {flag_key,name,flag_type,default_value,tags}
GET    /flags?status=&tag=
GET    /flags/{flag_key}
PATCH  /flags/{flag_key}
POST   /flags/{flag_key}/archive
GET/POST/PATCH/DELETE /flags/{flag_key}/rules?environment=    # targeting_rules
GET/POST/PATCH/DELETE /segments
```
Targeting-rule `conditions` validated against a published JSON Schema 2020-12:
```json
{"type":"array","items":{"type":"object","required":["attribute","operator","values"],
 "properties":{"attribute":{"type":"string"},
  "operator":{"enum":["eq","neq","in","not_in","gt","gte","lt","lte","contains","regex","semver_gt","semver_lt"]},
  "values":{"type":"array"}}}}
```
Every mutation writes an `audit_log` row (deferred wiring lands in Phase 7; emit now via a no-op-safe hook).

**Testing**:
- `Unit: condition with operator "frobnicate" → 422 schema validation error naming the field`.
- `Integration: create flag, add rule in production env, list rules → ordered by priority`.
- `Integration: duplicate flag_key in same org → 409`.
- `Integration: archive flag → status=archived, excluded from default list`.

#### 2.2 — Deterministic evaluation engine (Python reference)

**What**: A pure function `evaluate(flag, env, context) -> Evaluation` implementing rule matching, segment resolution, and consistent hashing for rollouts. This is the **reference implementation**; the TS core (Phase 4) is validated against it via shared fixtures.

**Design**:
```python
@dataclass(frozen=True)
class Evaluation:
    flag_key: str
    value: Any
    variant: str | None        # experiment variant_key if assigned
    reason: str                # OpenFeature reason: TARGETING_MATCH | SPLIT | DEFAULT | DISABLED | ERROR
    rule_id: str | None
```
Algorithm:
1. If flag disabled in env → `DEFAULT`, default_value.
2. Iterate `targeting_rules` ascending by `priority`; for each enabled rule:
   - Evaluate `conditions` against `context` (AND semantics). Resolve `segment_id` recursively (its `rules` array, same operators).
   - If matched and `rollout_percentage < 100`: bucket the unit. Include only if in-rollout.
   - On inclusion → return `serve_value`, reason `TARGETING_MATCH` (or `SPLIT` if percentage).
3. No rule matched → `DEFAULT`.

**Bucketing (must be identical across all SDKs)**:
```
h = sha256(f"{salt}:{bucketing_key}")            # salt = flag_key or experiment.id
bucket = int.from_bytes(h[:8], "big") / 2**64    # uniform in [0,1)
in_rollout = bucket < (rollout_percentage / 100)
```
For variant assignment with weights `[w0..wn]`, assign to the first variant whose cumulative weight exceeds `bucket * sum(weights)`. `bucketing_key` defaults to `context.user_id`, falling back to `anonymous_id`.

**Testing**:
- `Unit: same (salt,key) → identical bucket across 10k calls (determinism)`.
- `Unit: 100k synthetic keys at 30% rollout → 0.30 ± 0.01 inclusion (uniformity)`.
- `Unit: rule priority — lower-priority match wins over higher`.
- `Unit: semver_gt operator on "1.2.0" vs "1.10.0" → correct`.
- `Fixture-based: load shared/eval-fixtures.json (cases of context→expected Evaluation); all pass`. **This fixture file is the cross-SDK conformance contract.**

#### 2.3 — SDK config payload endpoint

**What**: `GET /sdk/config` returning the full bundle an SDK needs for offline local evaluation (RFC 8259 JSON), cacheable per RFC 9111.

**Design**:
Auth via SDK key; key_type gates content (client/mobile keys receive **no** server-only flag values or segment rules containing PII operators). Response:
```json
{"version":"<etag>","environment":"production","flags":[
  {"flag_key":"checkout_v2","flag_type":"boolean","default_value":false,
   "rules":[{"priority":0,"conditions":[...],"rollout_percentage":50,"serve_value":true,"segment":{...}}]}],
 "salts":{"checkout_v2":"<salt>"}}
```
`ETag` = sha256 of payload; honour `If-None-Match` → 304. Payload cached in Redis keyed by `(env_id, key_type)`, invalidated on any flag/rule mutation. `Cache-Control: max-age=30, stale-while-revalidate=300`.

**Testing**:
- `Integration: client key payload omits server-only flags`.
- `Integration: second GET with matching If-None-Match → 304, empty body`.
- `Integration: mutate a rule → ETag changes, cache invalidated`.
- `Unit: payload validates against published JSON Schema`.

### Definition of Done
Flags/segments/rules CRUD complete with audit hooks; reference evaluation passes the shared fixture suite; SDK config endpoint serves correct per-key-type payloads with working ETag caching.

---

## Phase 3: Experiment Configuration & Statistics Engine

### Purpose
Add experiments on top of flags, and build the statistical core — the project's primary technical differentiator. After this phase the platform can define experiments with variants and metrics and compute frequentist, Bayesian, sequential, CUPED-adjusted results with SRM detection. This is the rigour that incumbents under-deliver.

### Tasks

#### 3.1 — Experiment, variant & metric CRUD

**What**: REST resources for `experiments`, `experiment_variants`, `metrics`, `experiment_metrics`.

**Design**:
```
POST /experiments {flag_id,name,hypothesis,analysis_method,confidence_level,minimum_detectable_effect,use_cuped,...}
POST /experiments/{id}/variants {variant_key,is_control,traffic_weight,value}   # weights must sum to 100
POST /experiments/{id}/metrics {metric_id,role,guardrail_threshold,guardrail_direction}
POST /experiments/{id}:start    # draft→running; freezes variant weights, sets started_at
POST /experiments/{id}:stop     {winner_variant?,decision_reason}
GET  /metrics ; POST /metrics {metric_type,aggregation,data_source,query_config,higher_is_better}
```
Start guard: exactly one control variant, weights sum to 100, ≥1 primary metric, valid `mutual_exclusion_group` (no overlapping running experiment in same group on same flag surface).

**Testing**:
- `Unit: variant weights summing to 90 → 422`.
- `Unit: start experiment with no primary metric → 409`.
- `Integration: start experiment in exclusion group G while another runs in G → 409`.
- `Integration: stop running experiment → status=completed, ended_at set, audit row written`.

#### 3.2 — Frequentist & Bayesian analysis

**What**: `stats/frequentist.py` and `stats/bayesian.py` producing `experiment_results` rows.

**Design**:
Input is per-variant aggregates: `{n, sum, sum_sq}` (continuous) or `{n, conversions}` (binary).
- **Frequentist**: Welch's t-test (continuous) / two-proportion z-test (binary). Compute `absolute_lift`, `relative_lift`, two-sided `p_value`, and CI at `confidence_level`. `is_significant = p_value < (1 - confidence_level)`.
- **Bayesian**: Beta-Binomial conjugate (binary, prior `Beta(1,1)`) / Normal-Normal (continuous). Posterior sampling (50k draws) → `posterior_probability` = P(variant > control), 95% credible interval → CI columns.
```python
def analyze_frequentist(control: VariantAgg, variant: VariantAgg, conf: float) -> ResultRow: ...
def analyze_bayesian(control: VariantAgg, variant: VariantAgg, prior: Prior) -> ResultRow: ...
```
Multiple-comparison correction (Benjamini-Hochberg) applied across secondary metrics.

**Testing**:
- `Unit: known dataset (10000/500 vs 10000/600 conversions) → p_value and lift match scipy reference within 1e-6`.
- `Unit: identical control/variant → posterior_probability ≈ 0.5, not significant`.
- `Unit: BH correction reduces number of "significant" secondary metrics vs uncorrected`.
- `Unit: zero-sample variant → ResultRow with is_significant=False, no crash`.

#### 3.3 — Sequential testing (mSPRT) & CUPED & SRM

**What**: `stats/sequential.py` (always-valid inference), `stats/cuped.py` (variance reduction), `stats/srm.py` (sample-ratio mismatch).

**Design**:
- **mSPRT**: mixture Sequential Probability Ratio Test (Johari et al.). Produce an always-valid p-value and confidence sequence that permit continuous monitoring without alpha inflation. `is_significant` flips only when the always-valid p crosses the threshold; record interim looks.
- **CUPED**: given pre-experiment covariate `Y_pre`, adjust `Y_adj = Y - θ(Y_pre - mean(Y_pre))`, `θ = cov(Y,Y_pre)/var(Y_pre)`. Report `variance_reduction_pct`. Only applied when `experiments.use_cuped` and a `cuped_covariate` is set.
- **SRM**: chi-square goodness-of-fit of observed vs expected variant counts. `srm_detected = srm_p_value < 0.001`. When detected, downstream results are flagged unreliable.

**Testing**:
- `Unit: mSPRT under null (A/A, 50 sequential looks) → false-positive rate ≤ alpha across 1000 sims`.
- `Unit: CUPED with correlated covariate (ρ=0.7) → variance_reduction_pct ≈ 49% ± tolerance`.
- `Unit: CUPED with uncorrelated covariate → ~0% reduction, results unchanged`.
- `Unit: 50/50 design observing 5200/4800 of 10000 → srm_detected True; 5010/4990 → False`.

#### 3.4 — Analysis orchestration task

**What**: A Celery task `run_analysis(experiment_id, window)` that pulls aggregates, dispatches to the configured method, writes `experiment_results`, and evaluates guardrails.

**Design**:
Reads `experiment_metrics`; for each metric computes per-variant aggregates (Phase 5 supplies warehouse/exposure aggregation), runs the method, sets `guardrail_violated` when a guardrail metric breaches `guardrail_threshold` in the harmful `guardrail_direction`. Writes append-only result rows with full provenance (`analysis_method`, `data_window_*`, `cuped_applied`, `srm_*`). Scheduled hourly per running experiment via Celery beat.

**Testing**:
- `Integration (mocked aggregates): run_analysis writes one result row per (variant,metric)`.
- `Integration: guardrail metric breaching threshold → guardrail_violated=True on that row`.
- `Integration: SRM detected → result rows carry srm_detected=True`.

### Definition of Done
Experiments configurable and startable with guards; all four statistical modules pass simulation-based correctness tests; analysis task produces provenance-complete result rows; methods documented in `docs/methods.md` (CONSORT-style).

---

## Phase 4: TypeScript Evaluation Core & Browser/Node SDKs + OpenFeature/OFREP

### Purpose
Deliver the client-facing SDKs and OpenFeature conformance — the largest adoption lever per standards.md ("OpenFeature + OFREP is essentially table stakes"). The shared `eval-core` reproduces the Phase 2 reference algorithm and is validated against the same fixture file, guaranteeing no flicker and cross-runtime consistency.

### Tasks

#### 4.1 — `eval-core` TypeScript engine

**What**: Framework-agnostic local-evaluation engine mirroring `eval/` semantics exactly, including identical SHA-256 bucketing.

**Design**:
```typescript
export interface EvalContext { userId?: string; anonymousId?: string; attributes?: Record<string, unknown>; }
export interface Evaluation<T> { value: T; variant?: string; reason: Reason; ruleId?: string; }
export function evaluate<T>(flag: FlagConfig, ctx: EvalContext): Evaluation<T>;
```
Uses Web Crypto `crypto.subtle.digest("SHA-256", ...)` (available in browser, Node 20, and all target edge runtimes). Operators and rollout math byte-identical to Python. Loads the same `shared/eval-fixtures.json`.

**Testing**:
- `Unit (vitest): every case in shared/eval-fixtures.json → matches expected Evaluation`.
- `Unit: bucket for a fixed (salt,key) equals the value the Python reference emits` (cross-language golden values committed to fixtures).
- `Unit: semver and regex operators parity with Python suite`.

#### 4.2 — Browser/Node SDKs + OpenFeature provider

**What**: `sdk-js` (browser), `sdk-node` (server), `sdk-react` hooks, and a shared `openfeature-provider` implementing the OpenFeature provider interface.

**Design**:
```typescript
const client = new ABPClient({ sdkKey, environment, pollingIntervalMs: 30000 });
await client.init();                      // one fetch of /sdk/config, then fully local
client.getBooleanValue("checkout_v2", false, ctx);
client.track("purchase", { revenue: 4200 }, ctx);   // queues exposure/conversion

// OpenFeature
OpenFeature.setProvider(new ABPProvider({ sdkKey, environment }));
```
- Local evaluation after initial config fetch (zero per-request latency, no flicker).
- Background polling (and optional SSE/WebSocket per standards.md RFC 6455) refreshes config; ETag-aware.
- Exposure auto-fired on first evaluation of an experiment flag, batched and POSTed to `/v1/exposures`. Respects consent: if GPC/IAB-TCF signal denies, exposures are suppressed (`consent_status` set accordingly).
- OTel feature-flag semantic conventions emitted per evaluation; `traceparent` propagated.

**Testing**:
- `Unit: getBooleanValue returns default when key missing, reason=ERROR/DEFAULT`.
- `Unit (mocked fetch): init fetches config once; 1000 evaluations → still one fetch`.
- `Unit: OpenFeature conformance — provider passes the OpenFeature provider test harness`.
- `Unit: GPC=1 → no exposure POSTed`.
- `Integration (mock server): 304 on refresh keeps cached config`.

#### 4.3 — OFREP endpoint & Python/native SDK stubs

**What**: Server-side OFREP endpoint and a Python SDK (PyPI) so server-side/backend evaluation is covered; iOS/Android SDK scaffolds.

**Design**:
- OFREP: `POST /ofrep/v1/evaluate/flags/{key}` and bulk `POST /ofrep/v1/evaluate/flags` accepting `{context}` returning OpenFeature-shaped `{value, reason, variant, errorCode?}`. Backed by the Phase 2 reference engine (server-side evaluation eliminates flicker for SSR).
- Python SDK: local-eval client + OpenFeature provider mirroring `eval-core`, sharing the fixture suite.

**Testing**:
- `Integration: OFREP evaluate matches /sdk/config + eval-core result for same context`.
- `Unit (pytest): Python SDK passes shared eval-fixtures.json`.
- `Integration: OFREP bulk evaluate returns all flags in one call`.

### Definition of Done
`eval-core`, JS, Node, React, and Python SDKs all pass the shared fixture conformance suite; OpenFeature provider passes the official harness; OFREP endpoint live; consent gating verified.

---

## Phase 5: Exposure Ingestion & Warehouse-Native Analytics

### Purpose
Connect assignments to outcomes. Build high-throughput exposure ingestion and the warehouse-native metric engine that sources conversion data directly from BigQuery/Snowflake/Postgres — the structural market shift identified in research. After this phase, real experiments produce real, warehouse-backed results.

### Tasks

#### 5.1 — Exposure ingestion pipeline

**What**: `POST /v1/exposures` (single + batch) buffering through Redis Streams, flushed in batches to the partitioned `exposures` table.

**Design**:
- Endpoint accepts CloudEvents-1.0-shaped batch (`ce_type=com.abtesting.exposure.v1`). Validates SDK key, stamps `organization_id`, `sdk_type`, `trace_id`, `consent_status`, `is_first_exposure`.
- Dedup: `(experiment_id,user_id,variant_key)` first-exposure tracked in Redis set; only first exposure marked `is_first_exposure=true`.
- Consumer task batches 1000 rows / 2 s and does a single `COPY`/`INSERT ... ON CONFLICT`. Respects `consent_status='denied'` by dropping the row (privacy-by-design, ISO/IEC 29100).

**Testing**:
- `Integration: POST 500-event batch → all land in exposures, correct partition`.
- `Unit: duplicate (exp,user,variant) → only first is_first_exposure=true`.
- `Integration: consent_status=denied events → not persisted`.
- `Load: 10k events/s sustained for 60s → no buffer overflow, lag < 5s` (optional, marked slow).

#### 5.2 — Warehouse connector layer

**What**: Pluggable connectors for BigQuery, Snowflake, Postgres (+ generic SQLAlchemy) executing metric SQL against customer warehouses.

**Design**:
```python
class WarehouseConnector(Protocol):
    async def run_aggregation(self, sql: str, params: dict) -> list[Row]: ...
    async def test_connection(self) -> bool: ...
```
Credentials stored per-org (encrypted at rest, separate `warehouse_connections` config; reuse `metrics.data_source`). Connection registry resolves `metric.data_source` → connector.

**Testing**:
- `Integration (real Postgres-as-warehouse): run_aggregation returns expected rows`.
- `Unit (mocked BigQuery client): SQL dispatched, results mapped to Row`.
- `Integration: test_connection with bad creds → False, not exception`.

#### 5.3 — Metric SQL generation & aggregation

**What**: Generate per-variant aggregation SQL from `metrics.query_config` joined to exposure assignments, feeding the Phase 3 analysis task.

**Design**:
Given `query_config = {table, timestamp_col, user_id_col, value_col, where_clause}` and the experiment's exposure→variant mapping, generate:
```sql
SELECT e.variant_key,
       COUNT(DISTINCT m.{user_id_col}) AS n,
       SUM(m.{value_col})  AS sum_value,
       SUM(POWER(m.{value_col},2)) AS sum_sq
FROM {exposure_source} e
JOIN {table} m ON m.{user_id_col} = e.user_id
 AND m.{timestamp_col} BETWEEN e.first_exposure_ts AND :window_end
WHERE {where_clause}
GROUP BY e.variant_key;
```
Exposures are pushed to the warehouse (or the platform's own partition is queried for event-collector metrics). For CUPED, a second query pulls the pre-experiment covariate window. Output is the `VariantAgg` consumed by Phase 3.

**Testing**:
- `Unit: query_config → expected SQL string (golden)`.
- `Unit: where_clause is parameterised/escaped — injection attempt neutralised`.
- `Integration (Postgres warehouse): seeded conversions → correct per-variant n/sum/sum_sq`.
- `Integration: CUPED covariate query returns pre-window aggregates`.

### Definition of Done
Exposures ingest at target throughput with dedup + consent gating; all three warehouse connectors pass connection + aggregation tests; generated SQL is injection-safe and feeds correct aggregates into the analysis engine; an end-to-end experiment (assign → expose → convert → analyse) produces a significant result on seeded data.

---

## Phase 6: Management UI & Results Dashboards

### Purpose
Deliver the "polished managed UX" differentiator: a Next.js console for flags, experiments, metrics, and results with live significance curves. This makes the rigorous engine usable by product/growth teams, not just engineers.

### Tasks

#### 6.1 — Auth, app shell & flag/experiment management screens

**What**: OIDC sign-in, org/environment switcher, flag board, experiment list/detail/create wizard.

**Design**:
Next.js App Router; server components fetch via the typed OpenAPI client (generated from `/openapi.json`). Screens: Flag Board (status badges, last-modified, env compare), Experiment Wizard (flag → variants+weights → metrics → MDE/sample-size → review), Targeting Rule editor (condition builder mapping to the JSON Schema). shadcn/ui + Tailwind.

**Testing**:
- `E2E (Playwright): sign in via mock OIDC → land on flag board scoped to org`.
- `E2E: create experiment through wizard → appears in list as draft`.
- `E2E: toggle flag rule → audit entry visible in flag history`.

#### 6.2 — Results dashboard

**What**: Experiment results page with per-metric lift, confidence/credible intervals, significance-over-time curve, SRM and guardrail banners.

**Design**:
Recharts significance curve from `experiment_results` history (computed_at series). Banners: red guardrail-violated, amber SRM-detected, green significant-winner. Sample-size progress bar vs `target_sample_size`. "Declare winner" action → `POST /experiments/{id}:stop`.

**Testing**:
- `E2E: results page renders lift + CI for each metric from seeded results`.
- `E2E: guardrail_violated result → red banner shown, declare-winner disabled`.
- `E2E: SRM-detected → amber "results unreliable" banner`.

### Definition of Done
Operators can complete the full lifecycle (create flag → configure experiment → start → view live results → declare winner) entirely in the UI; Playwright E2E suite green; UI passes the react-best-practices checklist.

---

## Phase 7: Audit Log, Approval Workflow & Privacy/Security Hardening

### Purpose
Satisfy the enterprise/regulated requirements (ISO 27001 evidence, GDPR/GPC, OWASP API Top 10) that turn the project from a tool into a platform teams can trust in production. Wires the audit hooks placed in earlier phases into a real, queryable trail and adds production-change approvals.

### Tasks

#### 7.1 — Audit log & approval workflow

**What**: Populate `audit_log` on every mutation; gate changes in environments where `require_approval=true`.

**Design**:
Middleware/service wraps mutations, writing `{actor_id, actor_type, action, entity_type, entity_id, environment_id, diff(JSONB), ip_address, user_agent}`. Approval: a flag/experiment change targeting a require-approval env creates a `pending_change` requiring a second eligible user to approve before it applies (LaunchDarkly-style peer sign-off).
```
GET  /audit?entity_type=&entity_id=&actor=&from=&to=
POST /changes/{id}:approve   # second user; cannot self-approve
```

**Testing**:
- `Integration: PATCH flag → audit row with before/after diff`.
- `Integration: change in approval-required prod → status pending, not applied`.
- `Integration: author tries to self-approve → 403; second admin approves → applied`.

#### 7.2 — Privacy & security hardening

**What**: Consent enforcement end-to-end, rate limiting, and OWASP API Top 10 mitigations.

**Design**:
- Consent: `organizations.privacy_policy` default + per-exposure `consent_status`; GPC/IAB-TCF honoured at SDK and ingestion (drop on denied). DSAR endpoint: `DELETE /privacy/subject/{user_id}` purges exposures for a subject (GDPR erasure).
- Rate limiting (Redis token bucket) per SDK key and per API token.
- OWASP: object-level authz tests (BOLA) on every `/{id}` route, mass-assignment guards (Pydantic strict), security headers, TLS-only.

**Testing**:
- `Integration: DSAR delete → subject's exposures gone, audit records the erasure`.
- `Integration (BOLA): token for org A fetching org B object id → 404 across all resources`.
- `Integration: exceed rate limit → 429 with Retry-After`.
- `Security: mass-assignment of role via PATCH /users ignored`.

### Definition of Done
Every mutation audited with diffs; approval workflow blocks unapproved prod changes; consent/DSAR honoured; rate limiting active; an OWASP API Top 10 checklist passes (BOLA, broken auth, mass assignment, etc.).

---

## Phase 8: Edge SDKs & Streaming Updates

### Purpose
Cover the edge runtimes (Cloudflare Workers, Fastly Compute, Lambda@Edge) and real-time config push that eliminate the last latency/flicker gaps and match incumbent SDK breadth. These reuse `eval-core` so correctness is already guaranteed.

### Tasks

#### 8.1 — Edge adapters

**What**: `sdk-edge` adapters wrapping `eval-core` for Cloudflare Workers, Fastly Compute, and Lambda@Edge, with platform-native config caching (KV / cache API).

**Design**:
Each adapter fetches `/sdk/config` once per cold start, caches the bundle in the platform KV store, and evaluates locally at the edge (zero added latency, server-side correctness, no client flicker). Exposures buffered and flushed via `waitUntil`/background.

**Testing**:
- `Unit (Miniflare): Cloudflare adapter evaluates from KV-cached config, passes fixtures`.
- `Unit: cold start fetches config once; warm requests use cache`.
- `Integration: edge-fired exposures reach /v1/exposures`.

#### 8.2 — Streaming config updates (SSE/WebSocket)

**What**: Real-time push so flag/experiment changes propagate without waiting for the poll interval.

**Design**:
`GET /sdk/stream` (SSE per RFC 9110 + optional WebSocket RFC 6455) emits a `config-changed` event with the new ETag on any mutation (published via Redis pub/sub from the mutation path). SDKs re-fetch on receipt. AsyncAPI 3.0 document describes the channel.

**Testing**:
- `Integration: mutate flag → connected SSE client receives config-changed within 1s`.
- `Unit: SDK on config-changed re-fetches and swaps config atomically`.
- `Unit: AsyncAPI doc validates`.

### Definition of Done
Edge adapters pass fixture conformance under their runtime emulators; streaming delivers sub-second config propagation; AsyncAPI published; SDK breadth now spans browser, Node, Python, iOS, Android, and three edge runtimes.

---

## Phase 9: AI-Native Layer & MCP Server

### Purpose
Deliver the differentiating AI features and the green-field MCP server. These target the tedious, error-prone parts of experimentation (design, interpretation, guardrail monitoring) and make the platform legible to AI coding agents — an angle no incumbent ships.

### Tasks

#### 9.1 — AI suggestion services

**What**: Anthropic-backed services writing to `ai_suggestions`: experiment design, sample-size recommendation, NL result summaries, guardrail alerts, hypothesis generation, holdout prediction.

**Design**:
```
POST /ai/experiments/design        {hypothesis,surface} → {variants,metrics,sample_size,duration_days,rationale}
POST /ai/experiments/{id}/summary  → natural-language readout (CONSORT-style) of latest results
POST /ai/flags/stale-cleanup       → list of archivable stale flags with reasoning
```
Each call uses prompt caching (claude-api skill patterns) on the static system prompt + org metric catalogue. Sample-size recommendation combines an LLM rationale with a deterministic power calculation (so the number is statistically sound, not hallucinated). Results stored with `confidence`, `model_version`, `status=pending` for human accept/reject. ISO/TR 24028 trustworthiness: every suggestion shows its computed/grounded basis.

**Testing**:
- `Unit (mocked Anthropic): design suggestion parsed into ai_suggestions row with deterministic sample_size from power calc`.
- `Integration: summary endpoint cites actual result figures (no invented numbers — verified against result rows)`.
- `Unit: accept suggestion → status=accepted, accepted_by set`.

#### 9.2 — MCP server

**What**: First-party MCP server exposing experiment state and proposal tools to AI agents (Claude, Cursor, Copilot).

**Design**:
MCP tools per standards.md: `list_experiments`, `get_experiment`, `get_results`, `propose_experiment`, `analyse_metric_lift`, `summarise_winner`. Auth via platform API key; all calls tenancy-scoped and audited (`actor_type='ai'`). `propose_experiment` returns a draft (never auto-starts).

**Testing**:
- `Integration (MCP client): list_experiments returns only caller-org experiments`.
- `Integration: get_results returns latest result rows for an experiment`.
- `Integration: propose_experiment creates a draft experiment, audited as actor_type=ai`.
- `Integration: MCP call with wrong-org key → empty/denied, no leak`.

### Definition of Done
AI suggestions persist with grounded (non-hallucinated) statistical figures and accept/reject flow; MCP server exposes all six tools, tenancy-scoped and audited; AI actions appear in the audit log.

---

## Phase 10: Packaging, Supply-Chain Security & Release

### Purpose
Make the platform installable and the SDKs trustworthy to depend on. Self-hostable stack, signed/provenanced SDK artefacts (SLSA, sigstore), and published interface specs — closing the loop on the open-source, data-sovereign promise.

### Tasks

#### 10.1 — Self-host packaging

**What**: Production docker-compose + Helm chart for the full stack (api, worker, beat, postgres, redis, frontend).

**Design**:
`docker-compose.prod.yml` with health checks, env-driven config, and a one-command `make bootstrap` (migrate + seed default org/env/keys). Helm chart for Kubernetes self-host. Backup guidance for Postgres partitions.

**Testing**:
- `Integration: docker-compose up → /healthz green, can create flag + run seeded experiment end-to-end`.
- `Integration: make bootstrap → default org/env/admin/sdk keys created`.

#### 10.2 — SDK release pipeline with provenance

**What**: CI publishing JS/Node/Python/Swift/Kotlin SDKs to npm/PyPI/CocoaPods/Maven with SLSA v1.0 provenance and sigstore/cosign signatures.

**Design**:
GitHub Actions per NIST SP 800-204D: build → test (fixture conformance) → generate SLSA provenance → sign with cosign → publish. `sdk_keys.sdk_version` records the provenance-tracked version. OpenAPI 3.1 + AsyncAPI 3.0 published to `docs/`.

**Testing**:
- `CI: tag → all SDKs build, fixture suite passes, artefacts signed, provenance attached`.
- `Unit: published OpenAPI matches running app schema (no drift)`.
- `Integration: cosign verify on a published artefact succeeds`.

### Definition of Done
`docker-compose up` yields a working self-hosted platform; all SDKs publish with SLSA provenance and verifiable signatures; OpenAPI/AsyncAPI specs published and drift-checked; release runbook documented.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (schema, tenancy, auth)        ─── required by everything
    │
Phase 2: Flag mgmt + evaluation engine             ─── requires 1
    │        (defines shared eval-fixtures.json contract)
    ├──────────────┬───────────────────────────────┐
    │              │                                │
Phase 3:        Phase 4:                         (Phase 7 can start once 2 lands —
Stats engine    TS eval-core + SDKs + OFREP       audit hooks already seeded)
(requires 2)    (requires 2; consumes fixtures)
    │              │
    └──────┬───────┘
           │
Phase 5: Exposure ingestion + warehouse analytics  ─── requires 3 (stats) + 4 (exposures from SDKs)
           │
Phase 6: Management UI + dashboards                ─── requires 3,5 (needs results to display)
           │
Phase 8: Edge SDKs + streaming                     ─── requires 4 (reuses eval-core)  ── can parallel with 6
Phase 7: Audit + approvals + privacy/security      ─── requires 1,2  ── can parallel with 4/5/6
           │
Phase 9: AI layer + MCP server                     ─── requires 3,5 (needs real results to summarise)
           │
Phase 10: Packaging + supply-chain + release       ─── requires all
```

**Parallelism opportunities:**
- After Phase 2, **Phase 3 (stats)** and **Phase 4 (SDKs/OpenFeature)** can be developed concurrently — they share only the fixture contract.
- **Phase 7 (audit/privacy/security)** depends only on Phases 1–2 and can run in parallel with 4/5/6.
- **Phase 8 (edge/streaming)** depends only on Phase 4's `eval-core` and can parallel Phase 6.

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks in the phase implemented.
2. All unit and integration tests pass; cross-SDK fixture conformance suite green (Phases 2, 4, 8).
3. Linting and formatting pass: `ruff` + `mypy --strict` (Python); `eslint` + `prettier` + `tsc` (TS).
4. Docker build succeeds; the relevant service starts cleanly in docker-compose.
5. Feature works end-to-end (manual or E2E-verified) against the documented happy path.
6. New config options documented in README/`.env.example` with defaults.
7. New API endpoints appear in the auto-generated OpenAPI 3.1 spec (and AsyncAPI for streaming channels).
8. Alembic migration created, reversible, and applied in CI.
9. Every mutation emits an `audit_log` row (from Phase 7 onward; hooks present earlier).
10. Standards conformance verified where applicable: OpenFeature provider harness (Phase 4), OFREP shape (Phase 4), CloudEvents envelope (Phase 5), OWASP API Top 10 checklist (Phase 7), SLSA provenance + sigstore (Phase 10).
