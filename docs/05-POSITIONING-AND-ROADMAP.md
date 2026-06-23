# 05 — Positioning & Roadmap

## 1. Strategic positioning: "Local root, global branch"

Build with a global mindset; market with a localized focus.

- **Build** the engine **jurisdiction-agnostic** — authorized geographies, data scopes, and
  partners are configuration. No country is hardcoded.
- **Market** the README, demo, and launch campaign **entirely around the Nigerian CBN
  January 1, 2027 mandate.**

### README dual-positioning (reference)
> **SovereignCore — Data Residency Compliance, as Code.**
> **Immediate focus:** keep Nigerian payment transaction data in Nigeria for the **CBN 2027**
> mandate — without re-platforming.
> **Global capability:** a jurisdiction-agnostic engine for any data residency regime via
> configuration.

## 2. Product scope decisions (locked)

- **Full v1** — both layers, PostgreSQL + MySQL, PDF reports, reference UI, plugin interfaces,
  production-grade tests. See [`11-BUILD-PLAN.md`](./11-BUILD-PLAN.md) for definition of done.
- **No artificial deadline.** Build and test until v1 is done; launch prep (videos, posts)
  happens after the code ships.
- **Default data scope:** "payments & transactions," configurable.
- **Gateway:** Pingora (Rust), fail-closed, destination-only TLS default, opt-in REDACT.
- **Day-one engines:** PostgreSQL + MySQL.
- **Open-core** with separate commercial companion (brand TBD). See
  [`08-MONETIZATION-AND-LICENSING.md`](./08-MONETIZATION-AND-LICENSING.md).

## 3. Build philosophy

1. **Quality over speed** — compliance infrastructure must be trustworthy; tests are mandatory.
2. **DX ships with features** — see [`04-DEPLOYMENT-AND-DX.md`](./04-DEPLOYMENT-AND-DX.md) §1.
3. **Launch when ready** — demo video and social posts are **Phase 6 (launch prep)**, not a code
   shortcut.

## 4. Build phases

Detailed checklist, exit criteria, and locked technical decisions:
**[`11-BUILD-PLAN.md`](./11-BUILD-PLAN.md)**

Testing requirements:
**[`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md)**

Summary:

| Phase | Focus |
|-------|--------|
| 0 | Shared core, schemas, interfaces, CI |
| 1 | Localizer — Postgres + MySQL CDC → sink → reconciliation |
| 2 | Egress Gateway — Pingora, Discovery, Enforcement, geo |
| 3 | Evidence — PDF/JSON reports, verifier, reference UI |
| 4 | Plugins — example adapter, Debezium stub, profiles |
| 5 | Hardening — benchmarks, soak tests, security pass |
| 6 | **Launch prep** — video, README polish, social (after Phase 5) |

## 5. Launch demo script (record in Phase 6)

1. **Localize:** in-Nigeria datastore filling while load test runs; payment latency unchanged.
2. **Discover:** Gateway Discovery mode — live cross-border flow map.
3. **Enforce:** foreign analytics **blocked**; KYC call **redacted** (with TLS inspection enabled).
4. **Prove:** `sovereigncore report` + `sovereigncore verify` on camera.

## 6. Competitive landscape (why we exist)

No integrated OSS tool solves CBN payment-data localization + egress control + audit evidence
today. Teams DIY with Debezium + custom scripts + generic egress tools. SovereignCore's moat is
the **integrated product**, **Nigeria-first scope defaults**, and **DX**. See conversation
history / future `docs/13-LANDSCAPE.md` if documented.

## 7. Gate to start building

**Passed.** Documentation captures the idea; locked decisions are in place; build plan and
testing strategy exist. **Next step: Phase 0 implementation.**
