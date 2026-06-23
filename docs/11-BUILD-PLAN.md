# 11 — Build Plan

> **Philosophy:** Build the **full documented v1** — both layers, PostgreSQL + MySQL, PDF reports,
> reference UI, plugin interfaces, and production-grade tests. **No artificial deadline.** Ship
> when it is done, tested, and demoable. Launch prep (videos, social, outreach) happens **after**
> the code is ready.

## 1. v1 definition of done (the bar)

v1 is complete when **all** of the following are true:

### Product
- [ ] **Shared core:** canonical events (versioned schema), data scopes, policy engine, hash-chained
      audit ledger, public API (telemetry + control), NATS JetStream backbone.
- [ ] **Localizer:** native capture adapters for **PostgreSQL** and **MySQL**; sink adapters for
      **PostgreSQL** (primary) and extensible interface for others; resumable CDC; reconciliation.
- [ ] **Egress Gateway:** Pingora-based Rust data plane; Discovery + Enforcement; geo
      (MaxMind); ALLOW / REDACT / BLOCK; fail-closed default.
- [ ] **TLS posture:** destination-only by default; opt-in TLS termination for REDACT mode.
- [ ] **Evidence:** JSON + **PDF** compliance report; audit export; reconciliation report;
      coverage attestation; independent verifier CLI; **Ed25519-signed evidence bundle manifest**.
- [ ] **Reference UI:** open-source dashboard on the public API (fleet view of one deployment is
      fine for v1).
- [ ] **Plugin interfaces:** stable capture-adapter, sink-adapter, and scope-profile interfaces
      documented + at least one example plugin in `adapters/examples/`.
- [ ] **DX:** `docker-compose` demo, Helm chart, `init` / `validate` / `doctor` / `report` CLI,
      world-class Quick Start.

### Quality
- [ ] Test suite meets [`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md) — unit, integration,
      e2e, compliance scenarios; CI green on every PR.
- [ ] Benchmark harness exists; measured numbers documented in
      [`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md) §5 (meet or explain miss).
- [ ] No known P0/P1 bugs in the demo path.

### Launch prep (after code — not part of v1 code gate)
- [ ] Demo video recorded.
- [ ] README + architecture diagram polished.
- [ ] LinkedIn / X posts drafted.

## 2. Build sequence (order matters)

```
Phase 0 — Foundations          ████░░░░░░  shared core, schema, interfaces, CI skeleton
Phase 1 — Localizer            ████████░░  Postgres + MySQL CDC → sink → reconciliation
Phase 2 — Egress Gateway       ████████░░  Pingora proxy, discovery, enforce, geo
Phase 3 — Evidence & UI        ██████░░░░  reports, PDF, verifier, reference dashboard
Phase 4 — Plugins & breadth  ████░░░░░░  example plugin, Debezium bridge stub, docs
Phase 5 — Hardening            ████████░░  benchmarks, soak tests, security pass
         ─────────────────────────────────────────────────────────
         LAUNCH PREP (videos, posts) — only after Phase 5
```

Phases overlap where safe (e.g., Gateway spike can start during Localizer Phase 1), but **do not
skip tests** for a phase before moving on.

## 3. Phase details

### Phase 0 — Foundations
**Goal:** every later phase plugs into stable contracts.

Deliverables:
- Repo layout per [`03-ARCHITECTURE.md`](./03-ARCHITECTURE.md) §8.
- Canonical event schema v1 (`schemas/canonical_event_v1.json`).
- Policy config schema + default `payments_transactions` scope.
- Audit ledger (hash-chained append-only).
- Capture-adapter and sink-adapter Go interfaces.
- NATS JetStream wiring.
- Public API skeleton (OpenAPI spec).
- CI: lint, unit test, build images.

**Exit criteria:** interfaces compile; dummy adapter round-trips a canonical event; ledger
verifier passes on synthetic chain.

### Phase 1 — Localizer
**Goal:** payment records reliably mirrored into the in-country store.

Deliverables:
- PostgreSQL logical replication capture adapter.
- MySQL binlog capture adapter.
- PostgreSQL sink adapter (idempotent upsert by `record_identity`).
- Log-position tracking + reconciliation report.
- Scope classifier with conservative Nigeria default (see [`07-COMPLIANCE-AND-EVIDENCE.md`](./07-COMPLIANCE-AND-EVIDENCE.md) §8).
- `sovereigncore doctor localizer`.

**Exit criteria:** integration tests prove capture → sink → reconciliation for both engines;
source DB load test shows zero added write latency.

### Phase 2 — Egress Gateway
**Goal:** observe and control cross-border egress.

Deliverables:
- Pingora-based proxy binary (`gateway/`).
- Discovery mode (log all egress + geo classify).
- Enforcement: ALLOW / BLOCK by destination geo + allowlist.
- REDACT mode behind `tls.inspection.enabled: true` (opt-in CA).
- Fail-closed default; configurable fail-open.
- `sovereigncore doctor gateway`.

**Exit criteria:** e2e tests — foreign destination blocked, local allowed, discovery map
populated; p99 latency measured.

### Phase 3 — Evidence & Reference UI
**Goal:** prove compliance on demand.

Deliverables:
- `sovereigncore report` → JSON bundle + PDF (layout per [`07-COMPLIANCE-AND-EVIDENCE.md`](./07-COMPLIANCE-AND-EVIDENCE.md) §9).
- `sovereigncore verify` — ledger chain + bundle signature check.
- Reference dashboard (React or lightweight equivalent) on public API.
- Cross-border flow map view.

**Exit criteria:** generated bundle passes verifier; PDF renders all required sections.

### Phase 4 — Plugins & breadth
**Goal:** prove extensibility; stub the long tail.

Deliverables:
- Documented plugin authoring guide.
- Example capture adapter in `adapters/examples/`.
- Debezium bridge adapter **stub** (interface + README; full impl can follow v1.1).
- Compliance scope profile examples (`profiles/cbn-payments.yaml`).

**Exit criteria:** example plugin loads and emits canonical events in integration test.

### Phase 5 — Hardening
**Goal:** confidence to show a CTO.

Deliverables:
- Benchmark harness + documented results.
- Soak test (24h capture + gateway under load).
- Failure-mode tests (sink down, gateway down, NATS restart).
- Security review checklist (secrets, TLS, read-only CDC user).
- Final README + Quick Start.

**Exit criteria:** all [`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md) gates met.

## 4. What is explicitly v1.1 (after launch)

- MongoDB capture adapter.
- Debezium bridge (full implementation).
- OpenTimestamps / external anchoring for audit ledger.
- Commercial companion (separate repo — brand TBD).
- Additional jurisdiction profiles (GDPR, etc.).

## 5. Daily workflow (how we build)

1. **Pick one exit criterion** from the current phase.
2. **Write the test first** (or alongside) — see [`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md).
3. **Implement** the smallest change that passes.
4. **Update docs** if behavior or config changed.
5. **CI green** before moving to the next criterion.

## 6. Locked technical decisions (reference)

All previously open items are decided — see [`10-OPEN-QUESTIONS.md`](./10-OPEN-QUESTIONS.md) (remaining
items only) and:

| Decision | Choice |
|----------|--------|
| TLS default | Destination-only; REDACT requires opt-in TLS inspection |
| Gateway foundation | **Pingora** (Rust) |
| Day-one DB engines | **PostgreSQL + MySQL** |
| Event backbone | **NATS JetStream** |
| Tamper evidence | Hash-chain + **Ed25519-signed bundle manifest** |
| Sink failure | Backpressure + bounded buffer; never block source DB |
| Nigeria txn scope | **Conservative default** — when in doubt, in-scope |
| Regulatory citation | Press + secondary sources until official PDF obtained |
| Commercial brand | **TBD** when commercial product starts; Apache-2.0 OSS stays |
| Licensing | **Apache-2.0** for OSS; revisit only if cloud resale becomes a threat |
