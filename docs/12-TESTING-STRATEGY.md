# 12 — Testing Strategy

> SovereignCore is compliance infrastructure. **Tests are not optional decoration** — they are how
> we prove the tool does what we claim. This document defines OSS-standard testing expectations
> from day one of implementation.

## 1. Principles

1. **Test behavior, not implementation details** — especially for policy and classification logic.
2. **Every bug fix gets a regression test** before the fix merges.
3. **Compliance scenarios are first-class tests** — not an afterthought manual checklist.
4. **Tests are documentation** — each test file and significant test case has a comment explaining
   *what regulatory or operational guarantee* it protects.
5. **CI is the gate** — no merge with failing tests; no skipped tests without a linked issue and
   expiry date.
6. **Definition of done includes tests** — a feature without tests is incomplete.

## 2. Test pyramid

```
                    ┌─────────────┐
                    │   E2E /     │  docker-compose full stack, compliance scenarios
                    │  compliance │  (few, slow, high value)
                    ├─────────────┤
                    │ Integration │  real Postgres/MySQL in CI, NATS, sink writes
                    │             │  (moderate count)
                    ├─────────────┤
                    │    Unit     │  policy engine, classifier, hash chain, redaction
                    │             │  (many, fast)
                    └─────────────┘
```

## 3. Tooling (locked)

| Layer | Go (core, localizer, cli) | Rust (gateway) |
|-------|---------------------------|----------------|
| Unit | `testing` + **testify** | **cargo test** |
| Mocks | **gomock** or hand fakes for adapters | trait mocks |
| Integration | **testcontainers-go** (Postgres, MySQL, NATS) | integration tests behind `#[cfg(feature = "integration")]` |
| E2E | **docker-compose** + shell driver in `tests/e2e/` | same compose stack |
| Benchmarks | `testing.B` + **benchstat** in CI (nightly or on label) | **criterion** |
| Coverage | **go test -cover**; target ≥ **80%** on `core/`, `localizer/`, `cli/` | target ≥ **75%** on `gateway/` hot path |
| Lint | **golangci-lint** | **clippy** + **rustfmt** (deny warnings in CI) |

## 4. What each layer must prove

### 4.1 Unit tests (fast, no Docker)

**Core / policy engine**
- Authorized geography allows/blocks correctly.
- Default scope `payments_transactions` matches configured table/column patterns.
- **Conservative Nigeria classifier:** ambiguous transaction → in-scope.
- Fail-closed vs fail-open policy flag behavior.
- Hash-chain: valid chain verifies; single tampered entry fails verification.
- Ed25519 bundle signing and verification round-trip.

**Localizer (logic, not DB)**
- Canonical event construction from raw change rows.
- Idempotent sink key (`record_identity`) deduplication.
- Log-position monotonicity and gap detection.

**Gateway (Rust unit)**
- Geo resolution mock: NG vs US destinations.
- ALLOW / BLOCK decision without network.
- Redaction patterns (BVN, account number) on sample payloads.

### 4.2 Integration tests (testcontainers)

**PostgreSQL adapter**
- Insert row on source → canonical event emitted → sink row exists.
- Restart adapter → resumes from last LSN (no duplicate, no gap).
- Out-of-scope row → not mirrored.

**MySQL adapter**
- Same scenarios as Postgres via binlog.

**Sink failure**
- Sink unavailable → adapter buffers (bounded) → alerts metric increment → no source DB impact.
- Sink returns → backlog drains; reconciliation report shows eventual completeness.

**NATS**
- Event published → consumer receives → audit entry written.

### 4.3 E2E / compliance scenario tests (`tests/e2e/`)

Each scenario is a **named directory** with `README.md` (what it proves), `docker-compose.yml`,
and `scenario_test.go` or `scenario.sh`.

| Scenario ID | Proves |
|-------------|--------|
| `e2e-localize-postgres` | Payment row in foreign-hosted Postgres appears in NG sink within lag SLO |
| `e2e-localize-mysql` | Same for MySQL |
| `e2e-reconciliation` | Every source change in window has matching sink record (zero gaps) |
| `e2e-gateway-discovery` | Cross-border call appears in flow map; no blocking |
| `e2e-gateway-block` | Call to US destination blocked; audit entry `BLOCK` |
| `e2e-gateway-redact` | With TLS inspection enabled, BVN redacted in outbound KYC call |
| `e2e-fail-closed` | Gateway process killed → egress blocked (not leaked) |
| `e2e-report-bundle` | `sovereigncore report` output passes `sovereigncore verify` |
| `e2e-doctor` | `sovereigncore doctor` exits 0 on healthy stack; non-zero when misconfigured |
| `e2e-zero-payment-latency` | Load test: p99 app latency unchanged with Localizer running |

### 4.4 Benchmark tests

- Gateway: proxy overhead p50/p99/p999 vs direct connection at 1k / 10k rps.
- Localizer: capture lag p99 from commit to sink visible.
- Memory: RSS at idle and under load.

Results committed to `benchmarks/results/` (or CI artifacts); compared against targets in
[`06-TECHNOLOGY-STACK.md`](./06-TECHNOLOGY-STACK.md) §5.

## 5. Test comment standard

Every **test function** and **compliance scenario** must have a header comment:

```go
// TestLocalizer_Postgres_ResumesAfterRestart verifies that CDC capture resumes from the
// last acknowledged log position after a process restart, ensuring at-least-once delivery
// without silent gaps — a requirement for reconciliation-based compliance proof (see
// docs/07-COMPLIANCE-AND-EVIDENCE.md §3.3).
func TestLocalizer_Postgres_ResumesAfterRestart(t *testing.T) {
```

```rust
/// Test_gateway_blocks_foreign_geo proves that egress to a destination outside the
/// authorized geography is blocked and recorded as ComplianceViolation — covering the
/// strict localization reading (docs/02-SOLUTION.md §4).
#[test]
fn test_gateway_blocks_foreign_geo() {
```

## 6. CI pipeline (GitHub Actions)

```yaml
# Conceptual jobs — implement in .github/workflows/ci.yml
jobs:
  lint:       golangci-lint + clippy + rustfmt
  unit-go:    go test ./... -race -cover
  unit-rust:  cargo test
  integration: go test -tags=integration ./...  # testcontainers
  e2e:        docker compose -f tests/e2e/... up --abort-on-container-exit
  build:      docker build localizer, gateway, cli
```

- **PR:** lint + unit + integration (e2e on label or main only if slow).
- **main:** full suite including e2e.
- **nightly:** benchmarks + soak test (optional v1.0).

## 7. Test data & fixtures

- Synthetic payment records only — no real BVNs, accounts, or PII.
- Fixtures in `testdata/` with clear `README.md`.
- Scope patterns and policy YAML fixtures for Nigeria default in `testdata/policies/`.

## 8. Release gate

A version tag (`v1.0.0`) is cut only when:

1. All e2e compliance scenarios pass on `main`.
2. Coverage targets met (or documented exception with issue).
3. `sovereigncore doctor` and `sovereigncore verify` pass on the reference `docker-compose` stack.
4. Benchmark results recorded (meet target or documented with reason).
