# 03 — Architecture

> This document is the technical blueprint. It states the locked architectural decisions and the
> reasoning behind them. Items still genuinely undecided are listed in
> [`10-OPEN-QUESTIONS.md`](./10-OPEN-QUESTIONS.md). Definitions of technical terms are in
> [`09-GLOSSARY.md`](./09-GLOSSARY.md).

## 1. Architectural goals

1. **Never on the critical path for compliance capture.** Localization must add zero latency to
   payments and must never be able to break a transaction.
2. **No application code changes.** Adoption is configuration + infrastructure, not code edits.
3. **Engine-agnostic (non-negotiable).** Works across database engines via a thin adapter per
   engine; the core is neutral.
4. **Topology-agnostic.** Works for a single monolith with one database or a microservice estate
   with many databases and egress points.
5. **Policy-as-code.** All behavior is driven by version-controlled configuration; no hardcoded
   jurisdictions.
6. **Evidence-first.** Every action produces a tamper-evident, independently verifiable record.
7. **Self-hosted & customer-owned data.** Everything runs in the customer's infrastructure; the
   in-country datastore belongs to the customer.
8. **Low footprint, high throughput, low tail latency.** See
   [`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md) for how the stack delivers this.

## 2. The big picture

SovereignCore has **three architectural pieces**: two data planes (Localizer, Egress Gateway) and
one shared **Core** that both depend on.

```
                          ┌──────────────────────── SHARED CORE ────────────────────────┐
                          │  Canonical event model  │  Policy engine  │  Audit ledger    │
                          │  Data-scope definitions  │  Public API (telemetry + control) │
                          └───────▲───────────────────────────▲──────────────────────────┘
                                  │                            │
        ┌─────────────────────────┘                            └──────────────────────────┐
        │ DATA PLANE 1: LOCALIZER (Go, off-path)                 DATA PLANE 2: EGRESS GATEWAY (Rust, in-path)
        │                                                        │
  Primary DB(s) ──change log──► [ Capture Adapter ]        App egress ──► [ Gateway ] ──► foreign endpoints
        (WAL / binlog / oplog / change stream)                   │  Discovery (observe)
                       │ canonical events                        │  Enforcement (redact / block)
                       ▼                                         ▼
              [ Localizer pipeline ] ──► [ Customer's in-Nigeria datastore ]
```

The **canonical event model** is the contract that decouples everything: capture adapters produce
canonical events, and every downstream concern (localize, redact, block, audit, report) consumes
canonical events. This is what makes the system engine-agnostic — the core never knows or cares
which database produced an event.

## 3. Data plane 1 — The Localizer (data layer)

### 3.1 Purpose
Continuously mirror regulated records from the organization's databases into an in-country
datastore, creating the compliant system-of-record.

### 3.2 Mechanism: Change Data Capture (CDC), not inline proxying
The Localizer **tails the database's transaction log** — the same mechanism databases already use
for replication (PostgreSQL WAL, MySQL binlog, MongoDB change streams/oplog, etc.). It does **not**
sit in front of the database and does **not** intercept the application's writes.

Why this is the locked decision (and not an inline "write-local-then-forward" proxy):

- **Zero added latency / cannot break payments.** Reading the log is off the request path.
- **Avoids the dual-write / 2PC anti-pattern.** See [`01-PROBLEM.md`](./01-PROBLEM.md) §4 and
  [`09-GLOSSARY.md`](./09-GLOSSARY.md).
- **Reliable and resumable.** The Localizer tracks its position in the log (offset/LSN). After a
  restart or outage it resumes exactly where it left off → at-least-once delivery, no silent
  gaps. This log position is also the basis of the **reconciliation/completeness proof** (see
  [`07-COMPLIANCE-AND-EVIDENCE.md`](./07-COMPLIANCE-AND-EVIDENCE.md)).

### 3.3 The capture adapter interface (how engine-agnosticism is achieved)
There is no single mechanism that reads every database's changes. SovereignCore therefore defines
a **Capture Adapter interface**. Each adapter:

1. Connects to one database engine and consumes its native change feed.
2. Converts native change rows into the **canonical event model** (§5).
3. Tracks and reports its log position for resumability and reconciliation.

The core and everything downstream operate only on canonical events, so adding an engine means
writing one adapter — nothing else changes.

**Adapter sourcing strategy (to reach the "top ~20 engines" goal):**
- **Native first-party adapters (v1):** **PostgreSQL** (logical replication) and **MySQL**
  (binlog) — built in Go, lightweight, low footprint.
- **v1.1+:** MongoDB and additional engines; Oracle (LogMiner/XStream) explicitly later/harder.
- **Breadth:** Debezium bridge adapter (stub in v1, full implementation v1.1).
- **Community plugin model** for the long tail.
- **The Egress Gateway** as a universal fallback for environments where DB-level CDC is not
  available or not permitted.

### 3.4 The local sink (customer-owned)
The Localizer writes canonical records into a **sink** the customer runs inside Nigeria. The sink
is pluggable via a **Sink Adapter** interface (e.g., PostgreSQL, MongoDB, object storage). The
customer owns and operates this datastore; SovereignCore only writes to it. Delivery is
idempotent (keyed by a stable record identity) so retries never create duplicates.

### 3.5 Reliability when the sink is unavailable (locked)
If the in-Nigeria sink is temporarily down:
- The Localizer **never blocks or slows the source database** (read-only CDC).
- Events are held in a **bounded buffer** (configurable `localizer.buffer.max_events`); when full,
  the adapter **pauses consumption** at its last acknowledged log position (backpressure).
- Metrics and optional webhook **alerts** fire on buffer pressure and sink errors.
- On recovery, the adapter **resumes from the last acked position** — at-least-once delivery;
  sink writes remain idempotent.
- Reconciliation report flags any window where buffer was saturated (honest coverage).

Localizer and Gateway state are **independent**; correlation in the audit ledger uses
`record_identity` and timestamps. There is no distributed transaction between them.

### 3.6 Outbox pattern (optional, for stricter guarantees)
For teams that want application-level atomicity, SovereignCore supports the **transactional
outbox** pattern: the application writes its business row and an outbox row in the same database
transaction, and the Localizer captures the outbox. This is optional and requires a small
application change; CDC-on-the-business-tables remains the zero-code default.

## 4. Data plane 2 — The Egress Gateway (network layer)

### 4.1 Purpose
Observe, redact, or block regulated data attempting to leave the country.

### 4.2 Placement & foundation (locked: Pingora)
The Gateway sits on outbound (egress) traffic paths. Applications direct egress through it (e.g.,
via `HTTP_PROXY`/`HTTPS_PROXY` or service-mesh egress configuration). It is the one **in-path**
component, so it is built for minimal latency (see [`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md)).

**Proxy foundation: Pingora (locked).** The Egress Gateway is built on
[Pingora](https://github.com/cloudflare/pingora) — Cloudflare's Rust proxy framework designed for
very high throughput, low memory footprint, and predictable tail latency. Pingora is chosen over
Envoy (heavier, config/WASM-centric, C++ runtime) and a from-scratch Rust proxy (slower to reach
production quality) because it optimizes exactly for our hot path: transparent forward proxy,
sidecar deployment, and custom policy hooks in Rust without GC pauses.

### 4.3 Modes
- **Discovery (observe-only):** logs every cross-border flow and classifies which carry regulated
  data, changing nothing. Used first, to map exposure.
- **Enforcement:** applies policy — ALLOW / REDACT / BLOCK (see [`02-SOLUTION.md`](./02-SOLUTION.md) §4).

### 4.4 Failure posture
**Fail-closed by default** (on Gateway failure, block rather than leak), configurable to
fail-open. This is a per-deployment policy setting.

### 4.5 Payload inspection & TLS (locked)

**What actually satisfies the CBN expectation:** the directive requires payment transaction data to
be **stored and managed in Nigeria** and accessible to regulators. The **Localizer** is the
primary control that satisfies that — it creates the in-country system-of-record. The Gateway
supports the **strict localization** reading by preventing or sanitizing regulated data that
would otherwise leave via outbound APIs.

**Default posture (locked): destination-only enforcement.**

- Out of the box, the Gateway operates on **destination metadata** (host, IP, country via
  MaxMind) without terminating TLS or reading payloads.
- This enables **Discovery** (flow map) and **BLOCK** (geo + allowlist) **without** installing
  an internal CA — the lowest-friction path to compliance evidence on egress.
- This satisfies regulators for flows where **the entire regulated payload must not cross the
  border** (block the call entirely).

**Opt-in posture: TLS payload inspection for REDACT mode.**

- Field-level **REDACT** (mask BVN, account number, etc. while allowing an approved foreign
  partner call to succeed) requires reading HTTPS bodies → the organization must enable
  `gateway.tls.inspection.enabled: true` and install SovereignCore's internal CA on workloads.
- Document clearly: **REDACT is optional and CA-dependent**; **BLOCK + Localizer** is the
  compliance-safe baseline.

| Mode | TLS inspection | Satisfies |
|------|----------------|-----------|
| Localizer only | N/A | **Residency** — stored and managed in Nigeria |
| Gateway Discovery | No | Visibility — what leaves the country |
| Gateway BLOCK (default) | No | **Containment** — regulated flows to foreign destinations stopped |
| Gateway REDACT (opt-in) | Yes (CA required) | **Containment** — approved cross-border calls without raw PII |

## 5. The canonical event model

The canonical event is the shared contract across the whole system. Its **purpose** and **shape**
are locked; exact field names will be finalized during implementation.

Conceptually, every captured change or observed flow becomes a canonical event containing:

- **Identity:** a stable event ID and the stable identity of the underlying record (for
  idempotent writes and reconciliation).
- **Provenance:** source engine/adapter, source service/database, and the originating log position
  (offset/LSN) where applicable.
- **Scope classification:** which data scope(s) this event matches (e.g., `payments_transactions`).
- **Payload:** the regulated fields relevant to the matched scope (and, for the Gateway, the
  destination and destination country).
- **Timing:** event timestamp.

Illustrative shape (names not final):

```json
{
  "event_id": "…",
  "record_identity": "txn:TXN-991",
  "scope": ["payments_transactions"],
  "source": { "adapter": "postgres", "service": "ledger", "log_position": "0/1A2B3C4" },
  "occurred_at": "2027-01-15T10:42:11Z",
  "payload": { "amount": "500.00", "currency": "NGN", "account": "…", "reference": "TXN-991" }
}
```

## 6. The shared Core

### 6.1 Policy engine (policy-as-code)
Evaluates configuration to drive both planes: which data scopes are active, what the authorized
geographies are, which destinations/partners are allowed, and what redaction rules apply. The
engine is **jurisdiction-agnostic** — "Nigeria" is a configured value. Hot-path decisions in the
Gateway are evaluated with a fast, compiled/cached path; richer control-plane policy may use a
policy framework (e.g., OPA/Rego) off the hot path (see [`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md)).

### 6.2 Audit ledger (tamper-evident)
An append-only log of every decision and action from both planes. Each entry is **hash-chained**
to the previous one (`prev_hash` → `hash`), so any later alteration breaks the chain and is
detectable. The ledger is the source for all evidence/reporting and is independently verifiable
by an auditor's own tool. Mechanism details (hash-chain vs. signed vs. externally anchored) are in
[`10-OPEN-QUESTIONS.md`](./10-OPEN-QUESTIONS.md).

Illustrative audit entry:

```json
{
  "event_id": "…",
  "timestamp": "2027-01-15T10:42:11Z",
  "plane": "gateway",
  "action": "REDACT",
  "scope": ["payments_transactions"],
  "record_identity": "txn:TXN-991",
  "destination_host": "kyc.global-partner.com",
  "destination_country": "GB",
  "redactions_applied": ["bvn", "account_number"],
  "prev_hash": "…",
  "hash": "…"
}
```

### 6.3 Public API (telemetry + control)
A stable, documented API exposing (a) the event/telemetry stream and audit data for reading, and
(b) control operations (policy, modes). This API is a **first-class deliverable**, because:

- The optional commercial companion consumes it.
- Any customer can build their own UI/integration on it.
- It is what guarantees **no vendor lock-in** (see [`08-MONETIZATION-AND-LICENSING.md`](./08-MONETIZATION-AND-LICENSING.md)).

### 6.4 Internal event backbone
Canonical events flow between components over an internal backbone. Default is **NATS JetStream**
(lightweight, Go-native), with **Redpanda** (Kafka-API compatible, no JVM) as the alternative for
teams standardized on Kafka. See [`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md).

## 7. Topology: monolith vs. microservices (configurable)

SovereignCore is topology-agnostic because capture points and egress points are **declared in
configuration**, not assumed.

### Monolith (one app, one/few DBs)
- Localizer: one capture adapter on the primary DB.
- Gateway: one instance in front of the app's outbound traffic.
- Few capture points, few egress points → simplest setup.

### Microservices (many services, often DB-per-service)
- Localizer: **N capture adapters**, one per database that holds in-scope data, all feeding the
  same core.
- Gateway: deployed as a **sidecar per service/pod** (service-mesh friendly) or at shared egress
  gateways — all sharing one policy and one audit ledger.
- The internal event backbone is what lets many services fan into one compliance brain.

Honest trade-off: larger microservice estates require more capture/egress points to be wired up,
which raises the **coverage** question (an auditor will ask "is *everything* instrumented?"). The
evidence model therefore includes an explicit **coverage/scope attestation** (see
[`07-COMPLIANCE-AND-EVIDENCE.md`](./07-COMPLIANCE-AND-EVIDENCE.md)), and Discovery mode helps find
un-instrumented flows.

## 8. Repository & module structure (locked: one project, separable modules)

SovereignCore is **one open-source project / one repository / one brand**, organized as separable,
independently deployable modules. (The reasoning — shared core, combined value story, single
maintenance and community burden — is in the conversation record and summarized in
[`05-POSITIONING-AND-ROADMAP.md`](./05-POSITIONING-AND-ROADMAP.md).)

```
sovereigncore/                  (one OSS project, Apache-2.0)
├── core/        (Go)    canonical events, policy engine, audit ledger, public API, scope defs
├── localizer/   (Go)    CDC capture adapters + sink adapters + localizer pipeline → own container
├── gateway/     (Rust)  egress data plane (discovery / redact / block)            → own container
├── cli/         (Go)    onboarding, validation, report generation, ops
├── adapters/    (Go)    first-party capture & sink adapters + plugin interface
└── deploy/             Docker images, Helm charts, docker-compose, IaC templates
```

A customer can deploy **just the Localizer**, **just the Gateway**, or **both** — each ships as its
own container. If the Gateway ever develops a fully independent audience, it can be spun out into
its own project later; merging communities back together is far harder than splitting, so we start
unified.

## 9. End-to-end example (a Lagos payment)

1. A user in Lagos makes a payment; the app writes the transaction to its primary ledger DB
   (which may be hosted in a foreign cloud region).
2. **Localizer:** its capture adapter sees the new row in the DB change log, converts it to a
   canonical `payments_transactions` event, and writes it into the customer's in-Nigeria datastore.
   The payment was never delayed; the Localizer is off-path.
3. The app also calls a foreign KYC API as part of onboarding. That egress hits the **Gateway**.
4. **Gateway (Enforcement):** policy says this partner is approved but BVN/account must not leave →
   it **redacts** those fields, forwards the rest, and the call succeeds.
5. The app's analytics SDK tries to ship raw transaction logs to a foreign analytics region.
   Policy disallows regulated data to that destination → the Gateway **blocks** it.
6. **Audit ledger:** entries are written for the localized record, the redacted KYC call, and the
   blocked analytics call — each hash-chained.
7. **Prove:** the compliance officer later generates an evidence bundle covering all of it.

## 10. Cross-references for open items
- TLS inspection default, Gateway foundation (build vs. Envoy/Pingora specifics), tamper-evidence
  mechanism, canonical field names, day-one engine set, and benchmark targets are all tracked in
  [`10-OPEN-QUESTIONS.md`](./10-OPEN-QUESTIONS.md).
