# 02 — The Solution: SovereignCore

## 1. The core idea

SovereignCore makes regulated data **provably stay home** without forcing a re-platform. It does
this with two cooperating components that share one brain:

- **The Localizer** guarantees a compliant **in-country copy** of regulated records exists
  (satisfying the "stored and managed in Nigeria" residency requirement).
- **The Egress Gateway** controls and records what regulated data **crosses the border**
  (covering the stricter "don't let sensitive data leave" reading, and producing the visibility
  that lets a team understand their exposure).

Neither alone is sufficient (see [`01-PROBLEM.md`](./01-PROBLEM.md) §3). Together they cover both
the literal and the strict reading of the directive, and they reinforce each other.

## 2. The workflow we deliver: Localize → Discover → Enforce → Prove

### Step 1 — Localize (guarantee the in-country system-of-record)
The Localizer uses **Change Data Capture (CDC)**: it reads the organization's database change log
(WAL/binlog/oplog/change stream) *off to the side* and streams regulated records (by default,
payments & transactions) into a datastore the customer runs **inside Nigeria**.

- Because it reads the log rather than sitting in front of the database, it is **never in the
  payment request path**: it **adds zero latency to payments and cannot break them**.
- It is reliable: after an outage it resumes from its last recorded log position, so records are
  not silently lost (at-least-once delivery; downstream writes are idempotent).
- The local datastore is **owned by the customer**; SovereignCore writes into it but does not
  become it.

This step alone is what actually makes the organization compliant with the residency requirement.

### Step 2 — Discover (see everything leaving the country)
The Egress Gateway is deployed in **Discovery (observe-only) mode** first. It changes nothing —
it watches outbound traffic and produces a **map of every cross-border flow**: destination,
destination country, originating service, and which flows carry regulated data.

This answers the question every team is afraid of: *"What are we actually sending out of the
country right now?"* — which most organizations cannot answer today.

### Step 3 — Enforce (control what crosses the border)
Once the team understands their egress, they switch the Gateway to **Enforcement mode**, where it
can, per policy:

- **Redact / mask** regulated fields (e.g., BVN, account number) from requests that legitimately
  must reach an approved foreign endpoint (e.g., a global KYC provider), so sensitive identifiers
  do not leave even when the call does.
- **Block** disallowed cross-border flows entirely — including the option to block *all* egress
  carrying regulated Nigerian transaction data.

### Step 4 — Prove (generate verifiable evidence)
Everything the Localizer and Gateway do is recorded in a shared, tamper-evident audit ledger,
from which the organization can generate a **verifiable evidence bundle** for the CBN. The
detailed evidence model is in [`07-COMPLIANCE-AND-EVIDENCE.md`](./07-COMPLIANCE-AND-EVIDENCE.md).

## 3. How the two layers fit together (conceptual)

```
DATA LAYER — where the payment record is born and stored
  App ──write──► Primary DB (may be foreign-hosted) ──replicates──► caches / analytics / regions
                      │
                      └─ CDC taps the change log (OFF the request path)
                                │  normalized into canonical PaymentRecord events
                                ▼
                        [ Localizer ] ──► [ Customer's in-Nigeria datastore ]   ← system-of-record

NETWORK LAYER — where data tries to leave the country
  App ──HTTPS egress──► [ Egress Gateway ] ──► foreign APIs (KYC, card networks, SaaS, ...)
                              │  modes: Discovery (observe) | Enforcement (redact / block)
                              ▼
                        decisions + flows

SHARED CORE (used by both)
  canonical event model  •  policy engine (policy-as-code)  •  tamper-evident audit ledger  •  public API
```

## 4. The Egress Gateway decision model

For each outbound request the Gateway evaluates policy and produces one of three outcomes:

1. **ALLOW** — the flow is permitted (e.g., destination inside the authorized geography, or an
   explicitly approved partner). Logged as approved.
2. **REDACT** — the flow is permitted but carries regulated fields that must not leave; the
   sensitive fields are masked/stripped before forwarding. Logged with exactly what was redacted.
3. **BLOCK** — the flow is not permitted (e.g., regulated data heading to a destination outside
   the authorized geography). Stopped and logged as a violation.

Default posture is **fail-closed**: if the Gateway cannot make a decision (e.g., it is failing),
it blocks rather than leaks. This is configurable to fail-open for availability-first
deployments. Geography is resolved via an IP-to-country database (e.g., MaxMind) combined with
explicit allow/deny rules for known domains and partners.

## 5. Data scopes (what counts as "regulated data")

SovereignCore is driven by **data scopes** — configurable definitions of what data the system
cares about.

- It ships with a **default "payments & transactions" scope** enabled out of the box, aligned to
  the CBN directive.
- Teams can **add additional scopes** (e.g., customer PII, KYC documents) or **remove/replace**
  the default.
- Scopes are shared by both layers: the same scope definition tells the Localizer *what to copy
  locally* and the Gateway *what to watch/redact/block at the border*.

## 6. Why this is the right solution

- **It is a surgical fix.** No cloud-provider change, no application rewrite. The Localizer rides
  the existing database log; the Gateway sits at egress points. The organization keeps running
  while becoming compliant.
- **It cannot break payments.** The compliance-critical localization step is off the request
  path; only the Gateway is inline, and it is built for minimal latency with a fail-closed
  default that the team can tune.
- **It is tangible and demonstrable.** You can show the in-country store filling with records in
  real time, show a live map of cross-border flows, and show a blocked or redacted request.
- **It is engine- and topology-agnostic.** Works across database engines (via capture adapters)
  and across monolith or microservice estates (via declared sources and egress points).
- **It is policy-as-code.** Authorized geographies, partners, scopes, and redaction rules live in
  version-controlled configuration; when the regulator changes requirements, you change config,
  not the engine.
- **It produces proof as a byproduct.** Compliance evidence is generated continuously by the same
  machinery that does the work.

## 7. The solution in one sentence

> **SovereignCore keeps regulated payment data provably inside Nigeria — mirroring it into an
> in-country system-of-record without touching the payment path, controlling and recording what
> crosses the border, and generating verifiable evidence — so an organization meets the CBN
> January 1, 2027 mandate without re-platforming.**
