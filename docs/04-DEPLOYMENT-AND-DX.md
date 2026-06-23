# 04 — Deployment & Developer Experience

> Core constraint: **the maintainer must never become a 24/7 support desk.** SovereignCore must
> install and configure itself, supported by documentation and community — not by the author
> touching anyone's infrastructure. This document describes how teams adopt it across both
> monolith and microservice topologies.

## 1. The day-one ethos: pluggable, configurable, delightful to integrate

**This is a foundational, non-negotiable goal from the very first line of code, not a polish step
at the end.** SovereignCore must earn the reputation that the best-loved developer tools have:
something an engineer can drop in, understand quickly, trust immediately, and never fight.
A developer evaluating us should think *"this just works, and it got out of my way"* within
minutes — because compliance tooling that is painful to integrate simply will not get adopted
before the deadline.

This ethos is expressed through five concrete commitments. Every feature, API, config key, and
error message is judged against them:

### 1.1 Effortless to plug in
- **Minutes to first value.** A copy-paste Quick Start gets the Localizer capturing or the Gateway
  observing without reading the whole manual.
- **No application code changes** to adopt either component (config + infrastructure only).
- **One obvious way in** for each component (a single env var / a single config block), with
  advanced options available but never required.

### 1.2 Highly and easily configurable
- **One declarative config**, human-readable and version-controllable (policy-as-code), with a
  documented schema and a clear precedence order (file → env → flags).
- **Progressive disclosure:** sensible, compliance-safe **defaults out of the box**; complexity is
  opt-in. A newcomer needs a few lines; a power user can tune everything.
- **Config validation up front:** the tool validates configuration on load and on demand
  (`sovereigncore validate` / `doctor`) with **actionable** messages, never silent
  misconfiguration.
- **Everything important is configurable** (scopes, sources, sinks, geographies, partners,
  redaction, failure posture) — but nothing essential is *required* just to get started.

### 1.3 Pluggable by design
- **Stable interfaces** for capture adapters, sink adapters, data scopes, and UIs — adding an
  engine, a sink, or a scope means implementing one interface, nothing else changes.
- A **plugin/extension model** so the community can extend the tool without forking it.
- A **stable, documented public API** so any UI or integration (yours, a community one, or the
  optional companion) is a first-class citizen — **no lock-in** (see
  [`08-MONETIZATION-AND-LICENSING.md`](./08-MONETIZATION-AND-LICENSING.md)).

### 1.4 Delightful feedback & safety
- **A safe "try it" path:** Discovery mode lets teams see exactly what would happen before
  enforcing anything — like a sandbox, no risk to production.
- **Great errors:** every failure explains *what* went wrong and *how to fix it*, with a link to
  the relevant doc.
- **Fast, useful CLI:** `init`, `validate`, `doctor`, and clear status output — the developer is
  never guessing whether it's working.

### 1.5 Trustworthy over time
- **Stable, versioned APIs and config**, with **backward compatibility** and a clear deprecation
  policy — upgrades never surprise an integrator.
- **Documentation is a first-class deliverable**, example-rich, and treated as part of "done."

> **Definition of done for any feature includes its DX:** the config keys, defaults, validation,
> error messages, CLI surface, API surface, and docs ship *with* the feature — not later.

## 2. Distribution philosophy: a self-hosted toolkit

The OSS product is **not** a hosted service we operate. It is a set of lightweight container
images the organization pulls and runs **inside its own infrastructure** (AWS / GCP / Azure /
on-prem / hybrid). The customer keeps full custody of their data and their in-country datastore.

```
1. We build & publish    → container images (Localizer, Gateway, CLI) + Helm charts + compose files
2. The org pulls & runs   → inside their own infrastructure
3. The org owns the data  → the in-Nigeria datastore is theirs; we never hold their data
4. We stay the architect  → no operational responsibility for their traffic or data
```

(An optional commercial companion provides a hosted dashboard, but the OSS tool never depends on
it — see [`08-MONETIZATION-AND-LICENSING.md`](./08-MONETIZATION-AND-LICENSING.md).)

## 3. The two components, deployed

### 3.1 The Localizer (data layer)
What the team plugs in:
- A **read-only replication/CDC user** on each in-scope database, and the engine's change feed
  enabled (e.g., logical replication for PostgreSQL, binlog for MySQL, change streams for MongoDB).
- The **in-Nigeria sink** they want records written to (their PostgreSQL/Mongo/object store).
- Configuration declaring which databases, which tables/fields map to which **data scope**.

Properties:
- **No application code changes** (unless they opt into the outbox pattern).
- **Off the request path** → cannot break payments, adds no latency.
- Read-only on the source → the worst it can do to the source DB is consume replication resources,
  not corrupt data.

### 3.2 The Egress Gateway (network layer)
What the team plugs in:
- Point app egress at the Gateway (one environment variable like `HTTP_PROXY=...`, or service-mesh
  egress config). **No application code changes.**
- Optionally provide an internal CA if they want payload-level redaction over HTTPS (otherwise it
  runs destination-only).

Properties:
- **In-path**, so deployed close to the workload (sidecar or shared egress gateway).
- **Fail-closed by default**, configurable.
- Start in **Discovery mode** (safe, observe-only), then move to Enforcement.

## 4. Topology-agnostic deployment

Capture points and egress points are **declared**, so the same product fits any shape.

### 4.1 Monolith
```
[ App ] ──egress──► [ Gateway (1) ] ──► internet
   │
   └─ Primary DB ──change log──► [ Localizer (1 adapter) ] ──► [ in-NG datastore ]
```
- One Gateway instance, one capture adapter. Fastest path to compliant.

### 4.2 Microservices (Kubernetes / service mesh)
```
[ svc A ]─┐                         each pod: app + Gateway sidecar
[ svc B ]─┼─ egress via sidecars ─► [ Gateways ] ──► internet
[ svc C ]─┘                              │ shared policy + shared audit ledger
   │  each service DB ──change log──► [ Localizer adapters (N) ] ──► [ in-NG datastore ]
   └────────────────────────────── internal event backbone (NATS/Redpanda) ──────────────►
```
- One capture adapter per in-scope database; Gateway as a sidecar per service (or shared egress
  gateways). All instances share one policy and one audit ledger via the core.

### 4.3 Deployment modes summary
| Mode | Localizer | Gateway | Best for |
|------|-----------|---------|----------|
| Single container | 1 adapter | 1 instance | Monolith / small estate |
| Sidecar / DaemonSet | N adapters | per-pod sidecar | Kubernetes microservices |
| Shared gateway | N adapters | a few egress gateways | Mesh with centralized egress |

## 5. The plug-and-play developer experience

The repository must feel like a finished product. It ships with:

1. **IaC templates:** `docker-compose.yml`, Kubernetes manifests, and a **Helm chart** for both
   components.
2. **Configuration as files:** declarative config for data scopes, capture sources, sinks,
   authorized geographies, allowed destinations/partners, redaction rules, and failure posture.
3. **A validation/`doctor` command (CLI):** confirms the tool works — e.g., it verifies the
   Localizer is capturing and writing to the in-NG sink, and that the Gateway blocks a test
   foreign flow and allows a test local one. Turns "I think it works" into "I proved it works."
4. **A reference UI:** a basic open-source dashboard/report viewer built on the public API, so a
   team has something out of the box (and a template for building their own).
5. **World-class documentation:** a Quick Start clear enough that a junior engineer can stand it
   up unaided, answering: install? add a data scope? point my DB at it? choose a sink? run the
   Gateway in Discovery then Enforcement? generate a compliance report?

## 6. Onboarding flow (target experience)

```
LOCALIZER (compliance core)
1. pull the Localizer image
2. create a read-only CDC user + enable the DB change feed
3. configure: data scope(s), source DB(s), in-NG sink
4. start → records begin mirroring into Nigeria (no app changes, no latency)
5. run `sovereigncore doctor` → confirm capture + sink writes

GATEWAY (border control)
6. point app egress at the Gateway (one env var) — no app changes
7. start in Discovery mode → get a map of everything leaving the country
8. review the map, set policy, switch to Enforcement (redact/block), fail-closed
9. run `sovereigncore doctor` → confirm a foreign flow is blocked, a local one allowed

PROVE
10. generate a compliance evidence bundle for the auditor
```

## 7. Configurability principles

- **Declare, don't assume.** Every source and egress point is explicit configuration.
- **Scopes are central.** One default ("payments & transactions") ships enabled; teams add/remove
  scopes. The same scope drives both Localizer and Gateway.
- **Policy-as-code.** Config is version-controllable and reviewable like any other code.
- **Sensible, compliance-safe defaults.** Default scope on, Gateway fail-closed, Discovery first.

## 8. Staying an industry standard without becoming a support desk

- **GitHub Issues + Discussions** are the support channel; the community answers most questions.
- **Community plugins:** contributors add capture adapters, sink adapters, and compliance/scope
  profiles via a stable interface and PRs — coverage grows without the maintainer writing it all.
- **Documentation-as-support:** if the docs answer it, no one needs to email.
- **The commercial companion** is where customers who want hand-holding, SLAs, and a managed
  dashboard go — keeping paid support separate from OSS goodwill.

## 9. The maintainer's position
You are the architect of the tool the sector relies on, you get the recognition for solving the
CBN mandate, and you carry no operational responsibility for anyone's traffic or data. It is a
toolkit, not a service — and that is exactly what lets it scale.
