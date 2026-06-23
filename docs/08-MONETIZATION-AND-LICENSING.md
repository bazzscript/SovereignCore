# 08 — Monetization & Licensing

> The chosen model is **open-core**: a fully functional, no-lock-in OSS tool, plus a **separate
> commercial companion** that provides a hosted control plane (dashboards, fleet view, one-click
> reports, support). This document defines the boundary, the principles, and the licensing.

## 1. The model in one line

> **The OSS tool does the compliance work and is complete on its own. A separate company —
> operated by the project's creator — offers an optional hosted UI/control plane that any team can
> plug into in one or two lines of configuration, with no vendor lock-in.**

This mirrors well-established companies (Grafana + Grafana Cloud, Sentry, Supabase, PostHog,
GitLab): a strong OSS core plus a commercial convenience/assurance layer.

## 2. The three principles (non-negotiable)

### 2.1 The OSS core is fully functional and standalone — never crippled
The free tool includes the Localizer, the Egress Gateway, the policy engine, the tamper-evident
audit ledger, CLI report generation, the independent verifier, and a reference dashboard. An
organization can **achieve and prove compliance entirely with the OSS**, with no paid dependency.
This is essential: regulated banks will not build compliance on a tool they suspect is hobbled to
force an upsell.

### 2.2 No vendor lock-in — enforced by architecture
The commercial companion consumes the **same public API** (telemetry + control) that anyone else
can consume. So a customer may:
- use the hosted commercial dashboard, **or**
- build their own UI/integration, **or**
- use a community-built UI —
all against the identical, documented interface. "Plug in" means pointing instances at an endpoint
with a token — a one/two-line config change — not adopting a proprietary core.

### 2.3 The commercial offering is a separate brand/product/repo
The OSS project's documentation stays **vendor-neutral**: the hosted dashboard is mentioned once,
plainly, as *one* option alongside "build your own" and "use the reference UI." Detailed commercial
docs live in the commercial product's own repo/site, not in the OSS repo. This neutrality is what
earns community trust (and, in practice, drives more commercial signups).

## 3. What the OSS includes vs. what the commercial companion sells

| Capability | OSS (free, self-hosted) | Commercial companion (paid, hosted) |
|-----------|--------------------------|--------------------------------------|
| Localizer (CDC → in-NG store) | ✅ | (consumes OSS) |
| Egress Gateway (discover/redact/block) | ✅ | (consumes OSS) |
| Policy engine, data scopes | ✅ | UI for managing them |
| Tamper-evident audit ledger + verifier | ✅ | hosted, searchable |
| Compliance report (CLI, JSON/PDF) | ✅ | **one-click**, scheduled, branded |
| Dashboard | ✅ reference UI | polished, multi-tenant **fleet view** across all instances |
| Alerting, RBAC, SSO | basic / DIY | ✅ enterprise-grade |
| Managed connectors / onboarding help | community | ✅ |
| Support & SLAs, someone accountable | community | ✅ **(the core thing enterprises pay for)** |

The commercial product sells **convenience and assurance** (a hosted "press one button"
experience, fleet visibility, alerting, support, SLAs) — not core compliance capability.

## 4. The architectural requirement this imposes (locked)

Because both the commercial companion and customers' own UIs depend on it, the OSS must expose a
**stable, documented public API (telemetry + control)** as a **first-class deliverable** from the
start — not an afterthought. See [`03-ARCHITECTURE.md`](./03-ARCHITECTURE.md) §6.3. The "1–2 lines
to plug in" experience is: set the companion's endpoint + an access token in config; instances
begin streaming telemetry to it.

## 5. Licensing

- **OSS core license:** **Apache-2.0** (already in the repo). Permissive → maximizes adoption and
  naturally supports "anyone can build a UI / no lock-in."
- **Commercial companion:** **closed-source/proprietary**, owned by the separate company.
- **Trade-off acknowledged:** a permissive license also lets others (including large cloud
  providers) build competing UIs or hosted offerings. That is acceptable and on-brand for the
  no-lock-in promise. *If* protecting the hosted business from cloud-provider resale later becomes
  necessary, the options to evaluate are a copyleft/network license (AGPL) or a source-available
  license (BSL/SSPL) for specific components. This is **not** adopted now and is listed in
  [`10-OPEN-QUESTIONS.md`](./10-OPEN-QUESTIONS.md).

## 6. How this is reflected in the OSS docs
The OSS README and docs:
- emphasize **fully functional standalone**, **open public API**, **build-your-own-UI**, and **no
  lock-in**;
- include a brief, honest, one-line note that a hosted dashboard companion exists/is planned as an
  optional convenience;
- do **not** market or detail the commercial product beyond that pointer.
