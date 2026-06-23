# 09 — Glossary

Plain-English definitions of every key term used across this documentation, so nothing is assumed.

### Audit ledger
SovereignCore's append-only record of every decision and action from both the Localizer and the
Egress Gateway. Each entry is **hash-chained** to the previous one so tampering is detectable. It
is the source of all compliance evidence.

### Capture adapter
A small, engine-specific component that connects to one database engine, reads its native change
feed, and converts the changes into SovereignCore's **canonical event** format. Writing one adapter
is all it takes to support a new database engine.

### CBN (Central Bank of Nigeria)
Nigeria's central bank and financial-sector regulator. Issued the June 15, 2026 circular requiring
payment transaction data generated in Nigeria to be stored and managed in Nigeria by January 1,
2027.

### CDC (Change Data Capture)
A technique for capturing changes (inserts/updates/deletes) from a database by **reading its
transaction log** (the same log used for replication), rather than querying the database or sitting
in front of it. It is decoupled from the application, adds no latency to the original write, and is
resumable after outages. SovereignCore's Localizer is built on CDC.

### Canonical event
SovereignCore's single, engine-neutral data format that all components share. Capture adapters
produce canonical events; the policy engine, audit ledger, Localizer pipeline, and reporting all
consume them. This is what makes the system engine-agnostic.

### Data residency
The requirement that data **exists** within a country's borders. A local copy satisfies it; a
foreign copy may also exist. (Contrast with localization.)

### Data localization
The stricter requirement that data must **stay** within a country — cross-border replication,
backups, failover, and even identifier-bearing logs are prohibited unless explicitly allowed
(often only masked/anonymized). The CBN directive leans toward this.

### Data scope
A configurable definition of *what data SovereignCore cares about* (e.g., "payments &
transactions," which ships enabled by default). The same scope tells the Localizer what to copy
locally and the Gateway what to watch/redact/block. Teams can add, remove, or replace scopes.

### Debezium
A widely used open-source CDC platform that already supports many database engines. SovereignCore
can use it via a **bridge adapter** to gain engine breadth, accepting its heavier (JVM) footprint
off the hot path.

### Discovery mode
The Egress Gateway's observe-only mode: it watches and maps all cross-border traffic and what it
contains, **without blocking or changing anything**. Used first, to understand exposure.

### Dual-write problem
The reliability trap of trying to write the same data to **two independent systems** (e.g., a local
store and a foreign cloud) and keep them consistent in real time. The classic fix (two-phase
commit) is slow and fragile, so the payments industry avoids it. SovereignCore sidesteps it
entirely by using CDC instead of an inline write-and-forward proxy.

### Egress
Outbound network traffic — data leaving the organization's network toward the internet or external
services. SovereignCore's Gateway operates on egress.

### Egress Gateway
SovereignCore's network-layer component. It sits on outbound traffic paths and runs in Discovery
(observe) or Enforcement (redact/block) mode. It is the only in-path component and is written in
Rust for low latency.

### Enforcement mode
The Egress Gateway's active mode, where it applies policy: ALLOW, REDACT (mask sensitive fields),
or BLOCK.

### Fail-closed / fail-open
Failure behavior of the in-path Gateway. **Fail-closed** (the default) blocks traffic if the
Gateway cannot make a decision — safest for compliance. **Fail-open** allows traffic on failure —
safest for availability. Configurable per deployment.

### Localizer
SovereignCore's data-layer component. Uses CDC to mirror regulated records into the customer's
in-country datastore. Off the request path; written in Go.

### Outbox pattern
An optional, application-level technique where the app writes its business row **and** an "outbox"
row in the **same database transaction**, guaranteeing atomicity. A separate process (here, the
Localizer) reads the outbox. SovereignCore supports it for teams wanting application-level
guarantees; plain CDC remains the zero-code default.

### Policy-as-code
Defining all behavior (authorized geographies, scopes, allowed partners, redaction rules, failure
posture) in version-controlled **configuration** rather than hardcoded logic.

### Pingora
An open-source Rust framework for building high-performance proxies (originally from Cloudflare),
designed for very large scale with low memory and latency. A working-default foundation for
SovereignCore's Egress Gateway.

### Redaction / masking
Removing or obscuring sensitive fields (e.g., BVN, account number) from a request before it leaves
the country, so a legitimate cross-border call can proceed without exposing regulated identifiers.

### Reconciliation
Proving completeness: using the Localizer's tracked log positions to show every source change has a
matching localized record (no gaps). Key evidence for residency.

### Sidecar
A deployment pattern where a helper container runs alongside an application container (e.g., in the
same Kubernetes pod). The Egress Gateway can be deployed as a sidecar per service.

### Sink / sink adapter
The customer-owned in-country datastore the Localizer writes into (the "sink"), and the pluggable
component (sink adapter) that knows how to write to a specific datastore (PostgreSQL, MongoDB,
object storage, etc.).

### System-of-record
The authoritative copy of data. The CBN directive effectively requires a Nigerian system-of-record
for payment data; the Localizer creates it.

### Tamper-evident / hash-chaining
A property where each log entry includes a cryptographic hash of the previous entry, so any later
alteration of history breaks the chain and is detectable. Makes the audit ledger trustworthy to an
auditor.

### WAL / binlog / oplog / change stream
The native change logs of different databases that CDC reads: **WAL** (Write-Ahead Log, PostgreSQL),
**binlog** (MySQL), **oplog/change streams** (MongoDB), and equivalents in other engines.
