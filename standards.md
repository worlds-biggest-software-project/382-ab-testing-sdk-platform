# Standards & API Reference

> Project: A/B Testing SDK & Platform · Candidate #382 · Generated: 2026-05-06

This document catalogues industry standards, specifications, and competing-product API references relevant to building an open-source, AI-native A/B testing SDK and experimentation platform. Standards were chosen based on the project's core surfaces: feature-flag/experiment evaluation SDKs, event ingestion, statistical analytics, identity/targeting, secure transport, privacy compliance, and warehouse-native data models.

---

## Industry Standards & Specifications

### ISO Standards

- **ISO/IEC 5055:2021 — Automated Source Code Quality Measures**
  https://www.iso.org/standard/80623.html
  Useful baseline for SDK quality (reliability, security, performance) when shipping client libraries embedded in millions of end-user devices.

- **ISO/IEC 27001:2022 — Information Security Management Systems**
  https://www.iso.org/standard/27001
  Operational standard for the hosted experiment-management plane that stores experiment configurations, audience rules, and identifiers.

- **ISO/IEC 27018:2019 — Protection of PII in Public Clouds**
  https://www.iso.org/standard/76559.html
  Relevant when the platform processes user identifiers, geo, device, or behavioural attributes for targeting.

- **ISO/IEC 29100:2024 — Privacy Framework**
  https://www.iso.org/standard/85938.html
  Privacy-by-design principles for assignment storage, identity hashing, and analytics event capture.

- **ISO 5807:1985 / ISO/IEC 25010:2023 — Software Quality Models**
  https://www.iso.org/standard/78176.html
  Reference for measuring SDK characteristics (functional suitability, performance efficiency, compatibility) across runtimes.

- **ISO/TR 24028:2020 — Trustworthiness in AI**
  https://www.iso.org/standard/77608.html
  Applicable to AI-driven hypothesis generation, automated MDE/power calculations, and AI-suggested winner selection.

### W3C & IETF Standards

- **RFC 7231 — HTTP/1.1 Semantics**
  https://datatracker.ietf.org/doc/html/rfc7231
  Baseline for SDK→edge flag evaluation requests and event ingestion endpoints.

- **RFC 9110/9111 — HTTP Semantics & Caching**
  https://datatracker.ietf.org/doc/html/rfc9110
  Caching semantics for streaming/long-poll flag updates and CDN-fronted SDK config delivery.

- **RFC 8259 — JSON Data Interchange Format**
  https://datatracker.ietf.org/doc/html/rfc8259
  Wire format for flag evaluation payloads, exposure events, and config bundles.

- **RFC 7519 — JSON Web Token (JWT)**
  https://datatracker.ietf.org/doc/html/rfc7519
  Used for SDK client-key authentication and signed targeting context (e.g. server-vetted user attributes).

- **RFC 8446 — TLS 1.3**
  https://datatracker.ietf.org/doc/html/rfc8446
  Required transport for all SDK ↔ platform communication.

- **RFC 6455 — The WebSocket Protocol**
  https://datatracker.ietf.org/doc/html/rfc6455
  Real-time flag/config push to long-lived clients (browser, mobile, edge worker).

- **W3C Trace Context (Recommendation)**
  https://www.w3.org/TR/trace-context/
  Propagating `traceparent`/`tracestate` so that an experiment exposure can be correlated with the request span across services.

- **W3C Baggage**
  https://www.w3.org/TR/baggage/
  Carrying experiment assignment IDs across service boundaries for downstream targeting consistency.

- **W3C Do Not Track / Global Privacy Control (GPC)**
  https://www.w3.org/TR/tracking-dnt/ · https://globalprivacycontrol.org/
  Signals the SDK should respect when opting users out of analytic exposure logging.

- **IETF SCIM 2.0 — RFC 7643/7644**
  https://datatracker.ietf.org/doc/html/rfc7644
  User and group provisioning for the management plane (admins, viewers, experimenters).

### Data Model & API Specifications

- **OpenFeature Specification**
  https://openfeature.dev/specification/
  CNCF-incubating vendor-neutral feature-flag API. Defines provider interface, evaluation context, hooks, and exception model. **The single most important interoperability standard for this project** — implementing an OpenFeature provider is essentially table stakes.

- **OpenFeature Remote Evaluation Protocol (OFREP)**
  https://github.com/open-feature/protocol
  Emerging HTTP-based protocol for remote flag evaluation; lets any SDK speak to any compliant backend.

- **OpenAPI 3.1**
  https://spec.openapis.org/oas/v3.1.0
  For describing the management API (experiments, metrics, audiences, results).

- **AsyncAPI 3.0**
  https://www.asyncapi.com/docs/reference/specification/v3.0.0
  For describing streaming flag updates / exposure-event firehose channels.

- **JSON Schema 2020-12**
  https://json-schema.org/draft/2020-12/release-notes.html
  Validating experiment definitions, targeting rules, and metric configurations.

- **CloudEvents 1.0 (CNCF)**
  https://github.com/cloudevents/spec
  Standard envelope for exposure events and conversion events delivered to webhooks or warehouses.

- **OpenTelemetry — Logs, Metrics & Traces**
  https://opentelemetry.io/docs/specs/otel/
  SDKs should emit OTel spans/metrics for flag evaluation latency and expose exposure events as OTel logs/events.
  See also the OpenTelemetry Feature Flag semantic conventions:
  https://opentelemetry.io/docs/specs/semconv/feature-flags/

- **Iceberg / Delta Lake / Parquet**
  https://iceberg.apache.org/spec/ · https://delta.io/
  Warehouse-native storage formats for exposure and metric tables (the GrowthBook / Eppo model).

- **dbt — Analytics Engineering**
  https://docs.getdbt.com/
  De-facto layer for defining metrics on top of warehouse data; metric definitions can be exported via the dbt Semantic Layer.

- **Cube Semantic Layer / Open Semantic Interchange (OSI)**
  https://cube.dev/docs · https://www.opensemanticinterchange.org/
  Emerging cross-tool metric-definition standards that an A/B platform should consume rather than redefine metrics.

### Statistical & Experimentation Methodology Standards

While not formal standards bodies, these are the de-facto methodological references the platform must implement faithfully:

- **CONSORT 2010 Statement** — https://www.consort-statement.org/
  Reporting framework borrowed from clinical trials; informs experiment-result documentation.
- **Sequential Probability Ratio Test (SPRT)** & **Group Sequential Testing** — basis for "peeking-safe" stats engines (Optimizely Stats Engine, Statsig sequential testing).
- **mSPRT / Always-Valid Inference** — Johari et al., Optimizely; foundational for streaming significance.
- **CUPED** (Controlled-experiment Using Pre-Experiment Data) — Microsoft, 2013; variance-reduction technique now considered table stakes.
- **Bayesian A/B Testing** — used by GrowthBook, VWO; needs documented priors and credible-interval reporting.

### Security & Authentication Standards

- **OAuth 2.0 — RFC 6749 / RFC 6750**
  https://datatracker.ietf.org/doc/html/rfc6749
  Authorising third-party integrations (CI runners, dashboards) against the management API.

- **OAuth 2.1 (draft)**
  https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1
  Modern profile collapsing best-current-practice for new SDK auth flows.

- **OpenID Connect Core 1.0**
  https://openid.net/specs/openid-connect-core-1_0.html
  SSO into the management UI.

- **PKCE — RFC 7636**
  https://datatracker.ietf.org/doc/html/rfc7636
  Required for any first-party CLI or mobile admin tool.

- **OWASP API Security Top 10 (2023)**
  https://owasp.org/API-Security/editions/2023/en/0x00-introduction/
  Threat model for the management API.

- **OWASP ASVS 4.0.3**
  https://owasp.org/www-project-application-security-verification-standard/
  Verification baseline for the SaaS control plane.

- **NIST SP 800-63B — Digital Identity Guidelines**
  https://pages.nist.gov/800-63-3/sp800-63b.html
  Authenticator and session-management requirements for admin accounts.

- **NIST SP 800-204D — Secure Software Supply Chain for CI/CD**
  https://csrc.nist.gov/pubs/sp/800/204/d/final
  Relevant because SDKs ship via npm, PyPI, Maven, CocoaPods, etc.; SLSA provenance is increasingly expected.

- **SLSA v1.0**
  https://slsa.dev/spec/v1.0/
  Build-provenance framework for SDK artefact integrity.

- **Sigstore / cosign**
  https://www.sigstore.dev/
  Signing SDK releases and config bundles.

### Privacy & Compliance Frameworks

- **GDPR (Regulation (EU) 2016/679)**
  https://gdpr-info.eu/
  Lawful basis, DSARs, and data-minimisation obligations for storing user identifiers and exposure logs.

- **ePrivacy Directive (2002/58/EC) & national implementations**
  Cookie/consent rules affecting client-side SDK identifier persistence.

- **CCPA / CPRA (California)** — https://oag.ca.gov/privacy/ccpa
- **HIPAA** (US healthcare) — relevant for any health-vertical experimentation.
- **IAB TCF v2.2** — https://iabeurope.eu/tcf/
  Consent-string standard the SDK should consume before logging exposures in EU contexts.
- **Global Privacy Control** — https://globalprivacycontrol.org/
  Browser-side opt-out the SDK must honour.

### MCP Server Specifications

- **Model Context Protocol (MCP) — Anthropic**
  https://modelcontextprotocol.io/specification
  Relevant if the project exposes an MCP server that lets AI agents (Claude, Cursor, Copilot) read experiment status, propose new tests, or generate hypotheses from product analytics. Suggested MCP tools for an A/B testing platform:
  - `list_experiments`, `get_experiment`, `get_results`
  - `propose_experiment` (LLM-generated hypothesis with metric, audience, variant copy)
  - `analyse_metric_lift` (warehouse-backed)
  - `summarise_winner` (natural-language readout)

  The MCP angle is a strong AI-native differentiator and currently underserved by incumbents.

---

## Similar Products — Developer Documentation & APIs

### GrowthBook

- **Description:** Open-source warehouse-native experimentation platform. Evaluates flags in the SDK using a downloaded payload; runs analytics SQL directly against the customer's warehouse.
- **API Documentation:** https://docs.growthbook.io/api
- **SDKs/Libraries:**
  - JavaScript/TypeScript: https://docs.growthbook.io/lib/js
  - React: https://docs.growthbook.io/lib/react
  - Node.js: https://docs.growthbook.io/lib/node
  - Python: https://docs.growthbook.io/lib/python
  - Ruby, PHP, Go, Java/Kotlin, Swift, Flutter, Elixir: https://docs.growthbook.io/lib/
  - Edge (Cloudflare, Fastly, Lambda@Edge): https://docs.growthbook.io/lib/edge-utils
- **Developer Guide:** https://docs.growthbook.io/quick-start
- **Standards:** REST/JSON; OpenFeature provider available; warehouse-native (Snowflake, BigQuery, Redshift, Postgres, ClickHouse, Databricks, Athena, MySQL, Mixpanel).
- **Authentication:** API keys (read/write/admin scopes); SDK client keys for evaluation endpoints.
- **Licence:** MIT (self-host); commercial cloud tier.

### Statsig

- **Description:** Closed-source SaaS with high-performance SDKs and warehouse-native ("Data Connector") option; pioneered sequential testing at scale.
- **API Documentation:** https://docs.statsig.com/console-api/introduction
- **SDKs/Libraries:**
  - Client: JavaScript, React, React Native, iOS (Swift/Obj-C), Android (Kotlin/Java), Flutter, Unity — https://docs.statsig.com/client/introduction
  - Server: Node.js, Python, Go, Java, Ruby, Rust, .NET, PHP, Erlang/Elixir — https://docs.statsig.com/server/introduction
  - HTTP API for any unsupported runtime — https://docs.statsig.com/http-api
- **Developer Guide:** https://docs.statsig.com/getting-started
- **Standards:** REST/JSON; OpenFeature provider; OpenTelemetry traces for evaluation.
- **Authentication:** Server secret keys, client SDK keys, console API keys.
- **Licence:** Commercial; client SDKs source-available.

### PostHog

- **Description:** Open-source product-analytics suite that bundles feature flags, A/B testing, session replay, and event analytics in one self-hostable platform.
- **API Documentation:** https://posthog.com/docs/api
- **SDKs/Libraries:**
  - Web: posthog-js — https://posthog.com/docs/libraries/js
  - Server: Node, Python, Ruby, Go, PHP, Java, .NET, Rust, Elixir — https://posthog.com/docs/libraries
  - Mobile: iOS, Android, React Native, Flutter
- **Developer Guide:** https://posthog.com/docs/getting-started/install
- **Standards:** REST/JSON; OpenFeature provider; PostHog Query Language (HogQL) over ClickHouse.
- **Authentication:** Project API keys (public for client, personal for server).
- **Licence:** MIT core; some enterprise modules MIT-Expat with cloud-restriction clauses.

### LaunchDarkly

- **Description:** Market leader in feature management; experimentation built atop the flag platform with streaming SDK architecture.
- **API Documentation:** https://apidocs.launchdarkly.com/
- **SDKs/Libraries:** ~30 SDKs across client and server runtimes — https://docs.launchdarkly.com/sdk
- **Developer Guide:** https://docs.launchdarkly.com/home/getting-started
- **Standards:** REST/JSON, Server-Sent Events for streaming flag updates; OpenFeature provider; OpenAPI spec published.
- **Authentication:** SDK keys, mobile keys, client-side IDs, REST API access tokens (RBAC scoped).
- **Licence:** Commercial.

### Optimizely Feature Experimentation (formerly Full Stack)

- **Description:** Enterprise experimentation platform with strong server-side SDK ecosystem and the original publicly documented Stats Engine (sequential / always-valid inference).
- **API Documentation:** https://docs.developers.optimizely.com/feature-experimentation/reference/
- **SDKs/Libraries:** Java, Python, Ruby, PHP, Node.js, JavaScript, C#, Go, Swift, Android, Agent (REST proxy) — https://docs.developers.optimizely.com/feature-experimentation/docs/sdk-reference-guides
- **Developer Guide:** https://docs.developers.optimizely.com/feature-experimentation/docs/welcome
- **Standards:** REST/JSON; "Optimizely Agent" provides a uniform HTTP/gRPC interface; OpenFeature provider; OpenAPI spec for management API.
- **Authentication:** Personal access tokens, OAuth 2.0 for app integrations, SDK keys per environment.
- **Licence:** Commercial; SDKs Apache-2.0.

### Firebase A/B Testing (Google)

- **Description:** Managed A/B testing built on Firebase Remote Config and Google Analytics; optimised for mobile.
- **API Documentation:** https://firebase.google.com/docs/reference/remote-config/rest
- **SDKs/Libraries:** iOS, Android, Web, Flutter, Unity, C++ — https://firebase.google.com/docs/remote-config
- **Developer Guide:** https://firebase.google.com/docs/ab-testing
- **Standards:** REST/JSON over HTTPS; OAuth 2.0; integrates with GA4 event schema.
- **Authentication:** Google service account / OAuth 2.0; client uses Firebase App ID + API key.
- **Licence:** Proprietary; client SDKs Apache-2.0.

### Eppo

- **Description:** Warehouse-native experimentation platform popular for product-led growth teams; pioneered "next-gen" warehouse analysis with CUPED and sequential testing.
- **API Documentation:** https://docs.geteppo.com/reference/api
- **SDKs/Libraries:** JavaScript, React Native, iOS, Android, Node.js, Python, Java, PHP, Ruby, Go, Elixir, .NET — https://docs.geteppo.com/sdks
- **Developer Guide:** https://docs.geteppo.com/quick-starts/sdk-integration
- **Standards:** REST/JSON; OpenFeature provider; warehouse-native (Snowflake, BigQuery, Redshift, Databricks).
- **Authentication:** SDK keys per environment; admin API tokens.
- **Licence:** Commercial; client SDKs MIT.

### Unleash

- **Description:** Open-source feature management with experimentation add-ons; commonly self-hosted in regulated industries.
- **API Documentation:** https://docs.getunleash.io/reference/api/unleash
- **SDKs/Libraries:** Node, Java, Python, Ruby, Go, .NET, PHP, Rust; client SDKs for JS, React, Vue, Svelte, iOS, Android, Flutter — https://docs.getunleash.io/reference/sdks
- **Developer Guide:** https://docs.getunleash.io/quickstart
- **Standards:** REST/JSON, OpenAPI spec, OpenFeature provider, Unleash Edge for low-latency evaluation.
- **Authentication:** API tokens (admin/client/frontend), OIDC for UI SSO.
- **Licence:** Apache-2.0 core; commercial enterprise tier.

### Flagsmith

- **Description:** Open-source feature-flag platform with built-in segmentation and experimentation; supports edge evaluation via Cloudflare Workers.
- **API Documentation:** https://docs.flagsmith.com/clients/rest
- **SDKs/Libraries:** JavaScript, React, Node.js, Python, Ruby, Java, .NET, PHP, Go, Rust, iOS (Swift), Android (Kotlin), Flutter — https://docs.flagsmith.com/clients/overview
- **Developer Guide:** https://docs.flagsmith.com/quickstart
- **Standards:** REST/JSON, OpenFeature provider.
- **Authentication:** Environment keys (server-side / client-side), management API keys.
- **Licence:** BSD-3-Clause.

### OpenFeature (CNCF)

- **Description:** Vendor-neutral feature-flag specification and reference SDKs. Not a product but the interoperability layer this project should target first.
- **API Documentation:** https://openfeature.dev/docs/reference/intro
- **SDKs/Libraries:** Java, Node.js, Web (browser), Go, Python, .NET, PHP, Ruby, Rust, Swift, Kotlin/Android, React — https://openfeature.dev/ecosystem
- **Developer Guide:** https://openfeature.dev/docs/reference/concepts/provider
- **Standards:** OpenFeature Specification; OFREP (HTTP evaluation protocol); OpenTelemetry feature-flag semantic conventions.
- **Authentication:** Provider-defined.
- **Licence:** Apache-2.0.

### Split.io (Harness Feature Management & Experimentation)

- **Description:** Feature flag and experimentation suite; uses an "impression" data model that influenced industry conventions.
- **API Documentation:** https://docs.split.io/reference
- **SDKs/Libraries:** Java, .NET, Node, PHP, Python, Ruby, Go; JavaScript, React, React Native, iOS, Android, Flutter — https://help.split.io/hc/en-us/sections/4413507558669-SDKs
- **Developer Guide:** https://docs.split.io/docs/getting-started
- **Standards:** REST/JSON, Server-Sent Events streaming, OpenFeature provider.
- **Authentication:** SDK API keys (server-side, client-side, admin).
- **Licence:** Commercial; client SDKs Apache-2.0.

---

## Notes

- **Single most important standard to implement first:** the **OpenFeature Specification + OFREP**. Conformance instantly unlocks polyglot interoperability and removes the largest adoption barrier (rewriting flag-evaluation code) for teams migrating from another vendor.
- **Statistical methodology is unstandardised.** No formal body governs A/B testing math, so the project should publish a transparent methods document citing the SPRT / mSPRT / CUPED / Bayesian literature and follow CONSORT-style result reporting.
- **Warehouse-native is the structural shift in this market.** GrowthBook, Eppo, and Statsig's Data Connector show that storing exposures and metrics in customer-owned Snowflake/BigQuery/Databricks (Iceberg/Delta tables) is the modern default; the OSI / dbt Semantic Layer story is still maturing and is a credible AI-native angle.
- **MCP server is a green-field opportunity.** No incumbent (as of 2026-Q1) ships a first-party MCP server for experimentation; an open-source platform that lets Claude/Cursor/Copilot read experiment state and propose hypotheses would be genuinely novel.
- **Privacy signals (GPC, IAB TCF) are inconsistently honoured by incumbents.** A privacy-respecting SDK that gates exposure logging on consent state is a credible differentiator in EU markets.
- **Gaps in research:** Detailed conformance status of each vendor's OpenFeature provider was not exhaustively verified for this document — the OpenFeature ecosystem page is the authoritative live source.
