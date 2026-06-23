# 00 — Project Overview

> **Status:** Ready to build. See [`11-BUILD-PLAN.md`](./11-BUILD-PLAN.md) for the implementation
> plan and [`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md) for quality gates.

## 1. What SovereignCore is

**SovereignCore** is an open-source, self-hosted **data residency compliance toolkit**. Its job
is to help an organization guarantee — and *prove* — that regulated data which is supposed to
stay inside a country actually stays inside that country, without forcing the organization to
rewrite its applications or abandon its existing cloud.

SovereignCore is **two cooperating components that share one core**:

1. **The Localizer** (data layer) — continuously copies regulated records (by default, payment
   and transaction data) from the organization's databases into a datastore physically located
   inside the required country. This creates the in-country **system-of-record** the regulator
   demands. It does this using **Change Data Capture (CDC)** — it reads the database's change
   log *off to the side*, so it is **never in the live request path** and therefore **adds zero
   latency to payments and cannot break them**.

2. **The Egress Gateway** (network layer) — sits on the path of outbound (egress) traffic and
   **observes, redacts, or blocks** data attempting to leave the country. It runs in two modes:
   **Discovery** (watch and map everything leaving, change nothing) and **Enforcement**
   (redact sensitive fields / block disallowed cross-border flows).

Both components feed and are governed by **one shared core**: a single canonical event model,
a single policy engine (rules as configuration), and a single tamper-evident audit ledger. That
shared core is what makes these one product instead of two disconnected tools, and it is also
the **stable public API** that any dashboard (the user's own, a community one, or the optional
commercial companion) consumes.

## 2. The product workflow: Localize → Discover → Enforce → Prove

This is the spine of the entire product and the story we sell:

1. **Localize** — guarantee a compliant in-country copy of regulated data (the Localizer / CDC).
2. **Discover** — run the Egress Gateway in observe-only mode to see *everything* currently
   leaving the country and what it contains. Most organizations genuinely do not know this.
3. **Enforce** — switch the Gateway to redact sensitive fields and/or block disallowed
   cross-border flows.
4. **Prove** — generate verifiable, regulator-ready evidence that all of the above is happening.

## 3. Why it exists — the immediate trigger

On **June 15, 2026**, the **Central Bank of Nigeria (CBN)** issued a circular (signed by the
Director, Payments System Supervision Department, Dr. Rakiya Yusuf) requiring that **all payment
transaction data generated within Nigeria be stored and managed in Nigeria**, with full
compliance required by **January 1, 2027**. See [`01-PROBLEM.md`](./01-PROBLEM.md) for the exact
wording and analysis.

The overwhelming majority of Nigerian banks and fintechs run on global cloud platforms (AWS,
Google Cloud, Azure) whose default regions and managed services sit outside Nigeria. They now
have a hard deadline to (a) keep payment data in Nigeria and (b) *prove* they are doing so —
without the time to rip out and rebuild their entire stack first. SovereignCore is the tool
built precisely for that gap.

## 4. Who it is for

- **CTOs / Heads of Engineering** at Nigerian banks, fintechs, and payment service providers
  (PSPs) — personally accountable for meeting the January 1, 2027 deadline without breaking
  production.
- **Heads of Compliance / Risk Officers** — need defensible, auditor-ready evidence they can
  hand to the CBN, not just an engineer's verbal assurance.
- **Platform / DevOps / SRE teams** — must implement the controls across monolith *or*
  microservice estates without rewriting each service.
- **(Future) Any organization in any jurisdiction** with data residency obligations — GDPR (EU),
  APRA (Australia), DPDP (India), LGPD (Brazil), and others. The engine is jurisdiction-agnostic;
  the country is configuration.

## 5. Core design decisions (locked)

These are settled and the rest of the documentation assumes them:

1. **Two layers, one core.** Localizer (data layer) + Egress Gateway (network layer) + a shared
   core (canonical events, policy engine, audit ledger, public API).
2. **Localization is done with CDC, not an inline proxy.** Reading the database change log off
   to the side avoids the "dual-write" problem and adds zero latency to the payment path. See
   [`03-ARCHITECTURE.md`](./03-ARCHITECTURE.md) and [`09-GLOSSARY.md`](./09-GLOSSARY.md).
3. **Engine-agnostic by design (non-negotiable).** A neutral core plus a thin **capture adapter
   per database engine**, all normalizing into one canonical event format. Day-one support for a
   core set of engines, expanding toward the top ~20 via the CDC ecosystem and a community plugin
   model. The Egress Gateway is inherently engine-agnostic and acts as a universal fallback.
4. **The customer owns the in-country datastore.** SovereignCore writes *into* a local store the
   organization runs; it does not become that database. Data ownership stays with the customer,
   which is exactly what the regulator wants.
5. **Configurable data scopes.** The system can target one or many data scopes. It ships with a
   default **"payments & transactions"** scope enabled, which can be extended with additional
   scopes or removed/replaced.
6. **Fail-closed by default.** If the in-path Egress Gateway fails, it blocks (the
   compliance-safe choice), configurable to fail-open for availability-first deployments.
7. **Topology-agnostic.** Works for a single monolith with one database or a microservice estate
   with many databases and many egress points, driven entirely by declared sources and egress
   points.
8. **Build order: both layers ship together in v1**, on top of the shared core.
9. **Open-core business model.** The OSS tool is fully functional and standalone with no vendor
   lock-in; a separate commercial companion offers a hosted control plane (dashboards, fleet
   view, one-click reports, support). See [`08-MONETIZATION-AND-LICENSING.md`](./08-MONETIZATION-AND-LICENSING.md).
10. **Technology stack:** Go for the core, Localizer, capture adapters, and CLI; Rust for the
    Egress Gateway data plane; NATS JetStream (default) or Redpanda for the internal event
    backbone. See [`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md).
11. **Developer experience is a day-one, first-class requirement.** SovereignCore must be
    **easily pluggable, highly and easily configurable, and a genuine pleasure to integrate** —
    minutes to first value, no application code changes, sensible defaults with opt-in complexity,
    stable documented APIs/interfaces, great error messages, and a safe "try it" path. DX ships
    *with* every feature, not afterward. See [`04-DEPLOYMENT-AND-DX.md`](./04-DEPLOYMENT-AND-DX.md) §1.
12. **Gateway foundation: Pingora (Rust).** The Egress Gateway data plane is built on Pingora for
    throughput, low memory, and predictable tail latency. See [`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md).
13. **TLS default: destination-only; REDACT is opt-in.** Geo BLOCK + Localizer satisfies the core
    CBN expectation; field-level redaction requires explicit TLS inspection + CA. See
    [`03-ARCHITECTURE.md`](./03-ARCHITECTURE.md) §4.5.
14. **Day-one database engines: PostgreSQL and MySQL.** Native Go capture adapters; MongoDB and
    Debezium breadth in v1.1.
15. **Tamper evidence: hash-chain + Ed25519-signed bundle manifest.** See
    [`07-COMPLIANCE-AND-EVIDENCE.md`](./07-COMPLIANCE-AND-EVIDENCE.md).
16. **Build until v1 is done; no artificial deadline.** Full v1 scope and quality bar in
    [`11-BUILD-PLAN.md`](./11-BUILD-PLAN.md); tests in [`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md).

## 6. What "done well" looks like

- A team can stand up the Localizer against their database and have a compliant in-country copy
  flowing **without changing application code** and **without adding latency to payments**.
- A team can run the Egress Gateway in Discovery mode and, within minutes, see a map of
  **everything currently leaving the country** and what data it carries.
- A compliance officer can produce, on demand, a **verifiable evidence bundle** (report + audit
  ledger + reconciliation) that a CBN auditor can independently check.
- SovereignCore becomes the **reference open-source tool** Nigerian fintechs reach for when they
  think about the CBN mandate — and later, a credible global option for any residency regime.

## 7. What SovereignCore is **not**

- It is **not** a hosted SaaS that we operate on the customer's behalf. The OSS tool runs in the
  customer's own infrastructure. (A separate, optional commercial companion exists for those who
  want a hosted dashboard — but the OSS tool never depends on it.)
- It is **not** a full database/data migration product. It mirrors regulated records into a local
  store and controls egress; it does not move or re-platform entire databases.
- It is **not** a general-purpose inbound firewall or WAF. Its concern is **egress**, **data
  residency**, **regulated-record localization**, and **compliance evidence**.
- It is **not** a legal compliance guarantee. It is the technical control + evidence layer that
  makes demonstrating compliance practical. Legal interpretation of the directive remains the
  organization's (and its counsel's) responsibility.
- It is **not** crippled to upsell a paid tier. The OSS core can achieve compliance entirely on
  its own.

## 8. Guiding principles

1. **Local root, global branch.** Solve the specific Nigerian CBN 2027 problem first and
   completely; keep the engine jurisdiction-agnostic so it generalizes via configuration.
2. **Off the critical path wherever possible.** Compliance must never be the reason a payment is
   slow or fails. Localization is off-path by design; only the Gateway is in-path, and it is
   built for minimal latency.
3. **Policy-as-code.** All behavior is driven by version-controlled configuration, never
   hardcoded jurisdictions.
4. **Delightful, pluggable, configurable by default.** Adoption must be effortless and the tool a
   pleasure to integrate — this is a primary design driver, not a finishing touch. See
   [`04-DEPLOYMENT-AND-DX.md`](./04-DEPLOYMENT-AND-DX.md) §1.
5. **Evidence over assertion.** Every decision is recorded in a form a regulator can
   independently verify.
6. **No lock-in.** Stable, documented, open interfaces so customers are never trapped — including
   freedom from us.
7. **Zero-touch maintenance posture.** The tool installs and configures itself; documentation and
   community are the support, not the maintainer's inbox.

## 9. How to read this documentation

| # | Document | Purpose |
|---|----------|---------|
| 00 | This document | The whole idea at a glance + locked decisions |
| 01 | [The Problem](./01-PROBLEM.md) | The CBN June 15, 2026 circular, the cloud-leak reality, residency vs localization, the distributed-systems reality |
| 02 | [The Solution](./02-SOLUTION.md) | The Localize → Discover → Enforce → Prove product in detail |
| 03 | [Architecture](./03-ARCHITECTURE.md) | Shared core, CDC, canonical events, capture adapters, topology, repo layout |
| 04 | [Deployment & DX](./04-DEPLOYMENT-AND-DX.md) | How teams install it across monolith and microservice topologies |
| 05 | [Positioning & Roadmap](./05-POSITIONING-AND-ROADMAP.md) | Local-first/global-ready strategy and the phased build plan |
| 06 | [Technology Stack](./06-TECHNOLOGY-STACK.md) | Languages, foundations we build on, and the performance model |
| 07 | [Compliance & Evidence](./07-COMPLIANCE-AND-EVIDENCE.md) | How an organization proves compliance and what an auditor receives |
| 08 | [Monetization & Licensing](./08-MONETIZATION-AND-LICENSING.md) | Open-core model, the commercial companion, and licensing |
| 09 | [Glossary](./09-GLOSSARY.md) | Plain-English definitions of every technical term used |
| 10 | [Open Questions](./10-OPEN-QUESTIONS.md) | What is still genuinely undecided |
| 11 | [Build Plan](./11-BUILD-PLAN.md) | Full v1 definition of done, phases, locked decisions |
| 12 | [Testing Strategy](./12-TESTING-STRATEGY.md) | OSS-standard tests, CI, compliance scenarios |
