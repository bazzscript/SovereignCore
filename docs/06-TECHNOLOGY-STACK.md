# 06 — Technology Stack

> **Locked** technology choices and performance targets. Measured benchmark results are recorded
> during Phase 5 hardening (see [`11-BUILD-PLAN.md`](./11-BUILD-PLAN.md)).

## 1. The performance requirement, stated honestly

The product must handle high-volume payment environments with a tiny latency budget. Two honest
clarifications shape the design:

1. **The biggest latency win is architectural, not tuning:** the compliance-critical
   **localization is off the request path** (CDC reads the DB log on the side), so it adds **zero
   latency to payments by construction**. The only in-path component is the Egress Gateway.
2. **Right-sized throughput claim:** even the largest real payment systems operate in the
   *millions* of events/second aggregate. The correct, defensible goal is **very high throughput
   per node + horizontal scale-out + low, predictable tail latency (p99/p999)**.

## 2. Languages (locked split)

| Concern | Language | Why |
|--------|----------|-----|
| Core (events, policy, audit, API), Localizer, capture/sink adapters, CLI | **Go** | Easier contributor onboarding, huge cloud/infra ecosystem, strong concurrency; GC is fine off the hot path. |
| Egress Gateway data plane | **Rust** | The in-path component. No GC pauses → predictable low tail latency; minimal memory footprint. |

## 3. Component-by-component foundations (locked)

| Component | Choice | Why |
|-----------|--------|-----|
| Egress Gateway proxy core | **Pingora** (Rust) | Built for very high scale, low memory, low tail latency; Rust-native hooks for policy. Envoy rejected for v1: heavier footprint, config/WASM-centric, slower to customize for our narrow egress+geo use case. |
| CDC capture (v1) | **Native Go adapters:** PostgreSQL (logical replication), MySQL (binlog) | Lowest footprint; no JVM on the hot path. MongoDB deferred to v1.1. |
| CDC breadth (v1.1+) | **Debezium bridge adapter** | Engine long tail; JVM acceptable off hot path. |
| Internal event backbone | **NATS JetStream** | Go-native, lightweight, fast. Redpanda remains valid for Kafka-standard shops. |
| Audit ledger storage | **Embedded append-only store (RocksDB)** | Fast local writes. |
| Tamper evidence | **Hash-chain** on every entry + **Ed25519-signed manifest** on evidence bundle export | Independently verifiable without external anchoring (OpenTimestamps optional v1.1). |
| Policy engine | Compiled/cached hot path; **OPA/Rego** optional off hot path | O(1) per-request decisions on Gateway. |
| Geo / IP resolution | **MaxMind GeoIP** | Industry standard for egress geography. |
| In-country sink (v1) | **PostgreSQL** sink adapter primary; interface for others | Matches most Nigerian DC deployments. |
| Packaging & deploy | Docker, Kubernetes + Helm, docker-compose | See `deploy/`. |
| Observability | Prometheus + OpenTelemetry | Standard enterprise monitoring. |
| Reference UI | Lightweight web dashboard on public API | OSS; template for custom UIs. |
| Testing | testify, testcontainers-go, criterion, e2e compose | See [`12-TESTING-STRATEGY.md`](./12-TESTING-STRATEGY.md). |

## 4. What delivers low latency & low footprint

1. **Off-path localization (CDC)** — zero added payment latency.
2. **Pingora Gateway** — Rust, no GC pauses, minimal memory on the hot path.
3. **No JVM on the hot path** — Debezium only in optional breadth adapter.
4. **Hot-path policy precompiled/cached** — O(1) decisions.
5. **Horizontal scale-out** — more adapters/instances; shared core fans in.

## 5. Performance targets (locked — validate in Phase 5)

These are **acceptance targets** for v1 release. CI benchmark harness must measure them;
results committed to `benchmarks/results/`. If missed, document why before tagging `v1.0.0`.

| Metric | Target | How measured |
|--------|--------|--------------|
| Gateway added latency (p99) | **< 5 ms** vs direct proxy baseline | criterion / load test at 10k rps per instance |
| Gateway added latency (p999) | **< 15 ms** | same |
| Localizer capture lag (p99) | **< 2 s** source commit → sink visible | integration benchmark with testcontainers |
| Gateway memory (idle) | **< 128 MB** RSS | container metrics |
| Localizer memory (per adapter, idle) | **< 256 MB** RSS | container metrics |
| Payment path latency impact | **0 ms added** (Localizer) | load test: app p99 unchanged with Localizer running |

## 6. Why not the "simple inline proxy that writes locally"

An inline proxy that synchronously writes to the local store and forwards to the cloud
reintroduces the **dual-write / 2PC** anti-pattern. CDC (off-path) is the locked approach. See
[`01-PROBLEM.md`](./01-PROBLEM.md) §4 and [`09-GLOSSARY.md`](./09-GLOSSARY.md).
