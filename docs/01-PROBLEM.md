# 01 — The Problem

## 1. The regulation that created the deadline

On **June 15, 2026**, the **Central Bank of Nigeria (CBN)** issued a circular through its
**Payments System Supervision Department**, signed by its Director, **Dr. Rakiya Yusuf**. It was
addressed to deposit money banks, microfinance banks, mobile money operators, switching and
processing companies, payment terminal service providers, payment solution service providers,
super agents, and other licensed payments operators.

The circular contained three distinct directives. The one SovereignCore exists to address is
**data localisation**. The operative requirement, quoted across multiple outlets, reads:

> *"All Financial Institutions and participants facilitating payments within Nigeria shall ensure
> that payments transaction data generated within Nigeria are **stored and managed in Nigeria**
> in accordance with data protection laws and regulations applicable in Nigeria."*

Key facts:

- **Effective date / deadline:** full compliance required by **January 1, 2027** (an approximately
  six-month window from issuance).
- **Scope:** "payments transaction data generated within Nigeria."
- **Obligation type:** a **positive storage/residency obligation** — the data must be *stored and
  managed in Nigeria* — not, on its face, a blanket ban on all outbound traffic.
- **Consequences:** institutions that fail to comply face regulatory sanctions, reportedly up to
  fines or licence suspension.

(The same circular also requires Ultimate Beneficial Ownership (UBO) disclosure and introduces
market-structure/concentration limits, with a separate December 31, 2026 deadline. Those are out
of scope for SovereignCore.)

### Why the CBN issued it
The stated intent is to strengthen regulatory oversight, enhance data sovereignty, and — most
concretely — ensure Nigerian regulators and law enforcement can **access payment data directly**
during fraud, dispute, or financial-crime investigations, instead of going through foreign
companies and foreign legal processes. That intent matters: it tells us the regulator wants a
**Nigerian-resident, directly-accessible system-of-record**, not merely a promise that data
"didn't leave."

## 2. The underlying reality: the "cloud leak" risk

Today, a large majority of Nigerian banks and fintechs host critical customer and transaction
data on global cloud platforms (AWS, Google Cloud, Azure), whose default regions and managed
services are physically outside Nigeria. This creates three problems for the regulator:

### a. Lack of control / jurisdiction
The CBN cannot physically or legally audit servers in another country. If the authoritative
payment record lives in Frankfurt or Virginia, the regulator has no direct reach to it.

### b. Sovereignty risk
If a foreign government or a cloud provider restricts or revokes access, a meaningful slice of
Nigeria's financial system could be impaired by a decision made abroad.

### c. Data "bleed" (the silent problem)
Even when a company *intends* to keep data local, modern architectures constantly and
*accidentally* send data abroad:

- Application logs, crash reports, and traces shipped to foreign observability SaaS.
- Metrics and product analytics events sent to global dashboards.
- Customer metadata flowing to third-party tools (error tracking, feature flags, email/SMS,
  KYC providers, card networks, payment partners).
- Default managed-service endpoints that resolve to foreign regions.
- Cross-region database replicas, backups, and disaster-recovery copies.

Each is a small pipe through which regulated data leaves the country — usually without any
engineer explicitly deciding to send it there.

## 3. The distinction that drives the whole design: residency vs localization

This is subtle and critical, and the design depends on getting it right.

- **Data residency** = the data must **exist** inside the country. A local copy is sufficient; a
  foreign copy may also exist.
- **Data localization** (stricter) = the data must **stay** inside the country. Cross-border
  replication, failover, backups, and even logs/metadata carrying identifiers are **prohibited**
  unless explicitly permitted (often only in masked/anonymized form).

The CBN wording — *"stored and managed in Nigeria"* — is clearly at least a **residency**
requirement, and its sovereignty/direct-access intent leans toward **localization**. Some
industry coverage even framed it as "ending offshore payment processing."

**Implication for SovereignCore:** to be safe across both the literal reading and the strict
reading, the product must do **two things**, not one:

1. **Guarantee a local system-of-record exists** (satisfies residency — this is the Localizer).
2. **Control/limit what regulated data crosses the border**, masking it where it must leave
   (covers the strict localization reading — this is the Egress Gateway).

A tool that only blocks egress fails requirement 1 (it creates no local record). A tool that only
mirrors data locally may fail the strict reading of requirement 2 (sensitive data still flows
abroad unmasked). SovereignCore therefore does both.

## 4. The distributed-systems reality (why naive approaches fail)

A real bank or fintech is almost never "one app → one database." Understanding how they actually
store data is essential, because it rules out the naive solution.

### How data actually flows
- An application performs **one atomic write to a primary system-of-record** (e.g., the ledger
  database).
- That primary then **propagates** to many downstream places: read replicas, caches, search
  indexes, analytics warehouses, other microservices, and **other regions**.
- In microservice estates, there is often a **database-per-service**, so "payment data" is spread
  across many databases, plus heavy service-to-service and third-party egress.

### The dual-write trap
A tempting but wrong idea is to put a proxy in front of the application that synchronously writes
the payment to a local store *and* forwards it to the cloud, failing the request if the local
write fails. This recreates the **dual-write problem** — trying to keep two independent systems
consistent in real time. The payments industry has explicitly rejected this approach because the
classic fix (two-phase commit / 2PC) is slow, fragile under network partitions, and unsupported by
most message brokers. Doing it inline also couples application uptime and latency to the
compliance tool — unacceptable on a payment hot path.

### The industry-standard alternative (which SovereignCore uses)
Reliable, low-latency data mirroring is done with **Change Data Capture (CDC)**: a process tails
the database's transaction log (the WAL/binlog/oplog) — the same log that already powers
replication — and streams changes onward. It is decoupled (does not touch the request path),
adds no latency to the original write, and resumes from its last log position after an outage
(at-least-once delivery). This is how multi-region data residency is enforced in practice (pin
regulated rows to in-country nodes; mask data before any cross-border replication). See
[`03-ARCHITECTURE.md`](./03-ARCHITECTURE.md) and [`09-GLOSSARY.md`](./09-GLOSSARY.md).

## 5. Why existing approaches fall short

- **Full re-platforming / cloud migration:** necessary long-term, but far too slow and risky for
  a six-month deadline, and it does nothing to *prove* compliance to the regulator.
- **Manual audits / spreadsheets:** point-in-time, error-prone, instantly stale, and blind to
  continuous automated data bleed across dozens of services.
- **Generic firewalls / WAFs:** built for *inbound* threat prevention, not egress geographic
  policy, regulated-record localization, field-level redaction, or regulator-grade evidence.
- **Cloud-provider-native guardrails:** deepen lock-in to a foreign provider, differ across
  clouds, and rarely produce independent, portable proof a regulator will accept.
- **Inline "write-local-then-forward" proxies:** reintroduce the dual-write/2PC anti-pattern and
  add risk/latency to the payment path.

## 6. Who feels the pain

- **CTOs / Heads of Engineering:** accountable for hitting January 1, 2027 without breaking
  production.
- **Heads of Compliance / Risk:** need defensible, independently verifiable evidence, not
  engineering assurances they cannot check.
- **Platform / DevOps teams:** must implement controls across monolith or microservice estates
  without time or mandate to rewrite each service.

## 7. The problem in one sentence

> Nigerian payment institutions must ensure payment transaction data generated in Nigeria is
> **stored and managed in Nigeria** by January 1, 2027 and must **prove** it to the CBN — but
> their data is spread across foreign clouds and many databases, they cannot safely re-platform
> in time, and they have no fast, low-risk, audit-ready way to both keep the data home and
> demonstrate that they have.
