# A/B Testing SDK & Platform — Feature & Functionality Survey

> Candidate #382 · Researched: 2026-05-02

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| GrowthBook | Open source / SaaS | MIT (self-host); commercial cloud | https://www.growthbook.io |
| Statsig | SaaS | Commercial (free tier) | https://www.statsig.com |
| PostHog | Open source / SaaS | MIT (self-host); commercial cloud | https://posthog.com |
| LaunchDarkly | SaaS | Commercial | https://launchdarkly.com |
| Optimizely Feature Experimentation | Enterprise SaaS | Commercial | https://www.optimizely.com |
| Firebase A/B Testing | Managed cloud | Free (Google) | https://firebase.google.com/products/ab-testing |

## Feature Analysis by Solution

### GrowthBook

**Core features**
- Warehouse-native architecture: queries experiment data directly from BigQuery, Snowflake, Databricks, Postgres, and eight other sources — no separate data pipeline required
- 24 SDKs covering React, Python, Android, iOS, Go, Ruby, PHP, and edge runtimes; JS SDK is 9 KB with no network requests at evaluation time
- Stats engine supports Bayesian, Frequentist, and Sequential testing; includes CUPED variance reduction and Benjamini-Hochberg / Bonferroni multiple-metric corrections
- Sample ratio mismatch (SRM) detection flags statistical integrity issues automatically
- Visual editor for no-code website experiments without engineering involvement

**Differentiating features**
- Fully self-hostable under MIT licence, giving organisations complete data sovereignty
- SDK evaluation is entirely local after a one-time payload fetch — zero added latency per request
- Direct warehouse integration eliminates the need to re-instrument events or maintain a separate analytics pipeline

**UX patterns**
- Experiment dashboard showing status, sample size progress, and per-metric confidence intervals
- Feature flag management with targeting rules, gradual rollouts, and environment overrides
- Metric definitions reused across experiments for consistency

**Integration points**
- Slack notifications on experiment results
- Segment and Rudderstack as event sources
- REST API for programmatic experiment management

**Known gaps**
- Real-time flag evaluation requires a network call on first SDK initialisation (subsequent evaluations are cached locally)
- No built-in session replay or behavioural analytics (must pair with separate tools)
- Enterprise features (SCIM, SSO, advanced permissions) require paid cloud plan

**Licence / IP notes**
- MIT licence on core SDK and server; permissive with no copyleft obligations. Cloud-hosted version is commercial.

---

### Statsig

**Core features**
- Unified platform covering feature gates, experiments, dynamic config, and product analytics in a single product
- Stats engine with built-in variance reduction, sequential testing, switchback tests, multi-armed bandits, and contextual MABs (CMABs)
- Knowledge Graph links codebase, feature gates, experiments, users, and metrics for richer context
- AI-powered copilot assists with experiment design, metric selection, and result interpretation
- Warehouse-native mode available for organisations wanting data to remain in their own infrastructure

**Differentiating features**
- Automatic global holdout and experiment interaction management within a single platform
- High-performance SDKs with local evaluation; no per-request network latency
- Built-in session replay and product analytics alongside experimentation (no separate tool required)

**UX patterns**
- Unified console showing active gates, experiments, and analytics in a single view
- Pulse metric impact visualisation shows which downstream metrics shifted for each experiment variant
- One-click experiment launch from feature gate definition

**Integration points**
- Warehouse connectors for Snowflake, BigQuery, Redshift, and Databricks
- Slack, PagerDuty, and webhook alerting
- REST and GraphQL APIs; Terraform provider for infrastructure-as-code management

**Known gaps**
- Closed source; vendor lock-in for experiment history and statistical engine outputs
- Data export to external warehouses requires paid tier
- Pricing can escalate sharply at large event volumes

**Licence / IP notes**
- Proprietary SaaS. No open-source components in the core product.

---

### PostHog

**Core features**
- Unified platform: product analytics, session replay, feature flags, A/B testing, and surveys in one product
- Self-hostable on any cloud or on-premise infrastructure under MIT licence
- Feature flags with percentage rollouts, cohort targeting, and instant remote updates
- A/B and multivariate experiments with Bayesian statistical analysis and significance thresholds

**Differentiating features**
- Full session replay linked directly to experiment variants for qualitative debugging
- Single SDK captures analytics events and flag evaluations simultaneously
- EU-hosted cloud for GDPR-sensitive deployments; self-host for full data residency control

**UX patterns**
- Insights dashboard with funnel, retention, and path analysis linked to experiment cohorts
- Feature flag override for individual users during QA and debugging
- Experiment results page shows significance curves as sample accumulates

**Integration points**
- Data warehouse export (BigQuery, Snowflake, Redshift) on paid plans
- Zapier and webhook-based integrations to downstream tools
- REST API for flag and event management

**Known gaps**
- Statistical engine less sophisticated than GrowthBook or Statsig for advanced methods (CUPED, sequential)
- Self-hosted Kubernetes deployment requires meaningful DevOps capability to maintain
- Session replay storage costs can be significant for high-traffic products

**Licence / IP notes**
- MIT licence on the open-source edition. Cloud-managed version is commercial. MIT is permissive with no deployment obligations.

---

### LaunchDarkly

**Core features**
- Feature flag management platform with experimentation layered on top via Experimentation add-on
- Server-side and client-side SDK evaluation; edge evaluation via Cloudflare Workers and Fastly Compute
- Targeting rules based on user attributes, segments, percentage rollouts, and schedule-based releases
- Flag lifecycle management: stale flag detection and automated cleanup prompts

**Differentiating features**
- Industry-leading SDK ecosystem with SDKs for over 30 languages and frameworks
- Relay Proxy for high-availability, low-latency flag evaluation without direct SaaS dependency
- Code references: scans codebases to map which flags are used where, enabling safe deprecation

**UX patterns**
- Flag board with status badges, last-modified timestamps, and environment comparison
- Approval workflows requiring peer sign-off before production flag changes
- Audit log of every flag change with actor, timestamp, and diff

**Integration points**
- Jira, ServiceNow, and PagerDuty for change management workflows
- Amplitude, Mixpanel, and Heap for experiment metric sourcing
- Terraform and Pulumi providers for flag-as-code workflows

**Known gaps**
- Experimentation module is a paid add-on; base flag pricing plus experimentation can be expensive for smaller teams
- Statistical engine is less advanced than dedicated experimentation platforms
- No built-in product analytics or session replay

**Licence / IP notes**
- Proprietary SaaS. LaunchDarkly's SDKs are released under Apache 2.0; core platform is closed source.

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- SDK coverage for browser JS, Node.js, Python, Java, Go, iOS, and Android as a minimum
- Percentage-rollout and cohort-targeted flag evaluation
- Experiment dashboard with statistical significance indicators
- Environment separation (development, staging, production) for safe flag management
- Audit trail of all flag and experiment changes

### Differentiating Features
- Warehouse-native experiment analysis avoiding double instrumentation
- Sequential testing and CUPED variance reduction for faster, more accurate results
- Local SDK evaluation eliminating per-request network latency
- AI-assisted result interpretation and anomaly detection
- Edge runtime support (Cloudflare Workers, Lambda@Edge, Deno)

### Underserved Areas / Opportunities
- Guardrail metric enforcement: blocking experiment winners that regress latency, error rate, or revenue per user
- Experiment replay: re-analyse historical data under different statistical assumptions after an experiment closes
- Cross-experiment interaction detection for overlapping experiments on the same user surface
- Affordable mid-market tier combining warehouse-native analysis with polished managed UX

### AI-Augmentation Candidates
- Automated experiment design: AI suggests sample size, run duration, and metric mix given a hypothesis
- Natural-language result summaries for non-technical stakeholders
- Automated guardrail monitoring alerting teams before harmful variants are shipped
- Predictive holdout analysis estimating long-term impact from short-run experiment data

## Legal & IP Summary

GrowthBook (MIT) and PostHog (MIT) are the only open-source options in this set; both licences are permissive with no copyleft obligations, making them safe bases for a new platform. LaunchDarkly's SDKs are Apache 2.0 but its platform is proprietary. Statsig and Optimizely are fully proprietary; their statistical engines, SDK implementations, and experiment-data schemas are trade secrets. Building a new platform using established statistical methods (sequential probability ratio tests, CUPED, Bayesian conjugate priors) does not implicate patent risk as these are published academic techniques. Any implementation of LaunchDarkly's specific flag-evaluation algorithm or Statsig's Knowledge Graph concept would require independent design to avoid trade-secret claims.

## Recommended Feature Scope

**Must-have (MVP)**:
- Multi-language SDKs with local evaluation (no per-request latency) for browser, Node.js, Python, iOS, Android
- Feature flag management with percentage rollouts, cohort targeting, and environment separation
- Experiment configuration with variant definition and traffic allocation
- Statistical analysis: Bayesian or frequentist with significance thresholds and confidence intervals
- Warehouse-native metric sourcing (BigQuery, Snowflake, Postgres)
- Audit log and approval workflow for production flag changes

**Should-have (v1.1)**:
- Sequential testing to allow safe early stopping
- CUPED variance reduction for faster experiment convergence
- Guardrail metric tracking alerting on regressions in secondary metrics
- Edge SDK evaluation (Cloudflare Workers, Fastly Compute)
- SRM detection and data quality checks
- Experiment interaction detection across overlapping flags

**Nice-to-have (backlog)**:
- Visual no-code editor for website experiments
- AI-generated result summaries and next-action recommendations
- Automated stale flag detection and cleanup workflow
- Experiment replay with alternative statistical assumptions
- Multi-armed bandit allocation mode for optimisation experiments
