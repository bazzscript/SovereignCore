# SovereignCore — Project Documentation

> **Status:** Ready to build. Implementation plan: [`11-BUILD-PLAN.md`](./11-BUILD-PLAN.md).
> Quality gates: [`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md).

SovereignCore is an open-source, self-hosted **data residency compliance toolkit**. It keeps
regulated data (by default, payments & transactions) **provably inside a country** and generates
verifiable evidence — without forcing an application rewrite or cloud migration.

Its first focus is helping **Nigerian banks, fintechs, and PSPs** meet the **Central Bank of
Nigeria (CBN) data localisation directive** of **June 15, 2026**, effective **January 1, 2027**.

## The product in one picture

- **Localizer** (Go, off the request path, CDC) → mirrors regulated records into an in-country
  datastore. Zero latency to payments; cannot break them.
- **Egress Gateway** (Rust, in-path) → observes, redacts, or blocks data crossing the border.
- **Shared core** → canonical events, policy engine, tamper-evident audit ledger, and a stable
  public API.

Workflow: **Localize → Discover → Enforce → Prove.**

## Document index

| # | Document | What it covers |
|---|----------|----------------|
| 00 | [Project Overview](./00-PROJECT-OVERVIEW.md) | The whole idea + the locked decisions |
| 01 | [The Problem](./01-PROBLEM.md) | CBN June 15, 2026 circular; cloud-leak; residency vs localization; distributed reality |
| 02 | [The Solution](./02-SOLUTION.md) | Localize → Discover → Enforce → Prove, in detail |
| 03 | [Architecture](./03-ARCHITECTURE.md) | Shared core, CDC, canonical events, adapters, topology, repo layout |
| 04 | [Deployment & DX](./04-DEPLOYMENT-AND-DX.md) | Installing across monolith and microservice topologies |
| 05 | [Positioning & Roadmap](./05-POSITIONING-AND-ROADMAP.md) | Local-first/global-ready strategy and the phased plan |
| 06 | [Technology Stack](./06-TECHNOLOGY-STACK.md) | Go + Rust split, foundations, and the performance model |
| 07 | [Compliance & Evidence](./07-COMPLIANCE-AND-EVIDENCE.md) | How an org proves compliance and what an auditor receives |
| 08 | [Monetization & Licensing](./08-MONETIZATION-AND-LICENSING.md) | Open-core model, commercial companion, no lock-in |
| 09 | [Glossary](./09-GLOSSARY.md) | Plain-English definitions of every term |
| 10 | [Open Questions](./10-OPEN-QUESTIONS.md) | What is still genuinely undecided |
| 11 | [Build Plan](./11-BUILD-PLAN.md) | Full v1 definition of done, phases, locked decisions |
| 12 | [Testing Strategy](./12-TESTING-STRATEGY.md) | OSS-standard tests, CI, compliance scenarios |

## One-sentence pitch

> **SovereignCore keeps regulated payment data provably inside Nigeria — mirroring it into an
> in-country system-of-record without touching the payment path, controlling and recording what
> crosses the border, and generating verifiable evidence — so organizations meet the CBN
> January 1, 2027 mandate without re-platforming.**

## Naming note
The official and only name for this project is **SovereignCore**.
