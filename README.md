# SovereignCore

Localize → Discover → Enforce → Prove

**Data Residency Compliance, as Code.**

SovereignCore is an open-source, self-hosted toolkit that keeps regulated data (by default,
payments & transactions) **provably inside a country** and generates verifiable, auditor-ready
evidence — **without an application rewrite or cloud migration**.

**Immediate focus:** helping Nigerian banks, fintechs, and PSPs meet the **Central Bank of Nigeria
(CBN) data localisation directive** of June 15, 2026, effective **January 1, 2027**.

**Global capability:** a jurisdiction-agnostic engine for any data residency regime (GDPR, APRA,
DPDP, LGPD, …) via configuration.

---

> **Status: ready to build.** Full v1 plan: [`docs/11-BUILD-PLAN.md`](./docs/11-BUILD-PLAN.md).
> Tests: [`docs/12-TESTING-STRATEGY.md`](./docs/12-TESTING-STRATEGY.md). Ship when done; launch
> prep (video, posts) comes after.

## How it works

- **Localizer** *(off the request path, CDC-based)* — mirrors regulated records into an
  **in-country datastore you own**. Adds **zero latency to payments** and cannot break them.
- **Egress Gateway** *(in-path)* — **observes, redacts, or blocks** data trying to leave the
  country. Runs Discovery (watch) then Enforcement (redact/block); fail-closed by default.
- **Shared core** — canonical events, policy engine, tamper-evident audit ledger, and a stable
  **public API** (so you can use our reference UI, build your own, or plug in the optional hosted
  companion — **no vendor lock-in**).

**Workflow:** Localize → Discover → Enforce → Prove.

## Documentation

Start here: **[`docs/`](./docs/README.md)**

| Document | Description |
|----------|-------------|
| [Project Overview](./docs/00-PROJECT-OVERVIEW.md) | The whole idea + locked decisions |
| [The Problem](./docs/01-PROBLEM.md) | CBN 2026 circular, cloud-leak, residency vs localization, distributed reality |
| [The Solution](./docs/02-SOLUTION.md) | Localize → Discover → Enforce → Prove |
| [Architecture](./docs/03-ARCHITECTURE.md) | Shared core, CDC, canonical events, adapters, topology, repo layout |
| [Deployment & DX](./docs/04-DEPLOYMENT-AND-DX.md) | Monolith and microservice deployment |
| [Positioning & Roadmap](./docs/05-POSITIONING-AND-ROADMAP.md) | Strategy and phased build plan |
| [Technology Stack](./docs/06-TECHNOLOGY-STACK.md) | Go + Rust split and the performance model |
| [Compliance & Evidence](./docs/07-COMPLIANCE-AND-EVIDENCE.md) | Proving compliance to an auditor |
| [Monetization & Licensing](./docs/08-MONETIZATION-AND-LICENSING.md) | Open-core + commercial companion |
| [Glossary](./docs/09-GLOSSARY.md) | Plain-English definitions |
| [Open Questions](./docs/10-OPEN-QUESTIONS.md) | What's still undecided |
| [Build Plan](./docs/11-BUILD-PLAN.md) | Full v1 scope, phases, definition of done |
| [Testing Strategy](./docs/12-TESTING-STRATEGY.md) | OSS-standard tests and CI gates |

## License

[Apache License 2.0](./LICENSE)
