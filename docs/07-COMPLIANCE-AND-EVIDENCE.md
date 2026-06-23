# 07 — Compliance & Evidence

> How an organization using SovereignCore **proves** compliance, and what an auditor actually
> receives and can independently verify.

## 1. Principle: proof is a byproduct, not an afterthought

The Localizer and Egress Gateway continuously record everything they do into the shared,
tamper-evident **audit ledger**. Evidence is therefore generated *as the system works*, not
reconstructed later. The compliance officer's job becomes "generate the bundle," not "assemble the
proof by hand."

## 2. What the directive actually requires us to demonstrate

From [`01-PROBLEM.md`](./01-PROBLEM.md): payment transaction data generated in Nigeria must be
**stored and managed in Nigeria**, with regulators able to **access it directly**. So credible
proof must show:

1. **Residency / completeness** — every in-scope Nigerian record has a copy in the in-country
   store (nothing escaped without being localized).
2. **Location** — the in-country store is physically in Nigeria.
3. **Containment** — what regulated data crossed the border, what was blocked, and what was
   redacted.
4. **Integrity** — the evidence has not been altered.
5. **Direct access** — the regulator can query the Nigerian system-of-record directly.
6. **Coverage** — the boundary of what is being monitored is explicit and honest.

## 3. The evidence artifacts SovereignCore generates

### 3.1 Compliance Report (the headline artifact)
On-demand or scheduled, in **PDF** (for humans/regulators) and **JSON** (for SIEM ingestion).
Full layout is specified in **§9** below.

### 3.2 Tamper-evident audit ledger (export)
The append-only, **hash-chained** record of every decision/action from both planes. Each entry is
linked to the previous (`prev_hash` → `hash`); any alteration breaks the chain. Exportable for the
auditor and for the organization's own SIEM.

### 3.3 Reconciliation / completeness report (the "nothing escaped" proof)
Because the Localizer tracks its position in each source's change log (offset/LSN), it can
demonstrate that **every change between log position A and B has a matching localized record** —
i.e., zero gaps (or explicitly flagged gaps). This is the strongest evidence for residency.

### 3.4 Cross-border data-flow map
The Discovery/Enforcement output: where data went, destination country, originating service, and
which flows carried regulated data — observed and over time.

### 3.5 Residency attestation
Metadata evidencing that the in-country sink is located in Nigeria (region/data-center
identifiers), to support the "stored *in Nigeria*" claim. (Ultimate physical proof remains the
organization's infrastructure/data-center contracts; SovereignCore attests to what it is
configured against and observes.)

### 3.6 Coverage / scope attestation (the honesty clause)
An explicit statement of **what is being monitored**: which databases/sources are captured and
which egress points are proxied. This bounds exactly what the evidence proves. It is essential
because the reports prove what flowed **through** SovereignCore — not what bypassed it (see §5).

## 4. Why an auditor can trust it (verifiability, not "trust me")

1. **Independently verifiable.** The hash-chained ledger ships with a **verifier tool the auditor
   runs themselves** to confirm the chain is intact. The evidence bundle **manifest is signed
   with Ed25519** at export time — tampering with the bundle breaks signature verification.
2. **Open source.** The regulator can inspect *how* SovereignCore decides and logs. Transparent
   code earns trust that a black box cannot.
3. **Direct access by design.** The regulator can be given read-only access to the Nigerian
   system-of-record (and a read-only dashboard), which is the exact capability the directive wants.

## 5. The honest limitation (designed-for, not hidden)

The evidence proves what passed **through** SovereignCore; it cannot prove anything about a path
that **bypasses** it. Therefore:

- The **coverage/scope attestation (§3.6)** always accompanies the report, so the proven boundary
  is explicit.
- **Discovery mode** is a tool to *find* un-instrumented flows and push coverage toward 100%.
- Honest scoping is a feature: it is what keeps the evidence credible rather than offering false
  assurance.

## 6. Where the UI fits

- The **OSS** ships report generation via the CLI plus a **reference dashboard** on the public API
  — fully sufficient to produce and verify evidence.
- The **commercial companion** offers a polished, hosted "one-click report," fleet-wide views,
  alerting, and RBAC for compliance teams that want convenience and support — but it adds no
  capability the OSS lacks for actually proving compliance. See
  [`08-MONETIZATION-AND-LICENSING.md`](./08-MONETIZATION-AND-LICENSING.md).

## 8. Regulatory source citation (locked)

Until the official CBN circular PDF is obtained directly:
- SovereignCore documentation cites the **June 15, 2026** circular as reported by reputable
  Nigerian press and industry coverage (BusinessDay, Punch, Guardian, etc.).
- The operative quoted requirement remains: payment transaction data generated within Nigeria
  must be **stored and managed in Nigeria**, effective **January 1, 2027**.
- When the primary PDF is available, it will be linked from the README and quoted verbatim in
  [`01-PROBLEM.md`](./01-PROBLEM.md).

This is technical interpretation, not legal advice. Organizations should validate with counsel.

## 9. Compliance Report PDF layout (locked v1)

The v1 PDF is a **structured compliance summary**, not a legal opinion. Sections in order:

| § | Section | Contents |
|---|---------|----------|
| 1 | **Cover** | Organization name, reporting period (from → to), generated at (UTC), SovereignCore version, bundle ID |
| 2 | **Executive summary** | 3–5 sentences: localized N records; observed/blocked/redacted M egress events; coverage posture |
| 3 | **Regulatory context** | One paragraph citing CBN June 15, 2026 data localisation requirement; scope: payments & transactions |
| 4 | **Localization summary** | Total records localized; by source DB; reconciliation status (complete / gaps flagged); max capture lag |
| 5 | **Egress summary** | Flows observed; blocked (count + top destinations); redacted (count); allowed local (count) |
| 6 | **Coverage attestation** | List of instrumented capture sources + egress points; explicit boundary of what is proven |
| 7 | **Residency attestation** | Configured in-country sink location (region/DC identifiers) |
| 8 | **Integrity** | First/last ledger `event_hash`; manifest Ed25519 signature; `sovereigncore verify` command to reproduce |
| 9 | **Appendix reference** | Pointer to accompanying JSON bundle (audit export, reconciliation detail, flow map) |

JSON bundle mirrors the same sections as machine-readable fields plus the full hash-chained
ledger excerpt for the period.

## 10. "Data generated in Nigeria" — conservative default (locked)

CBN has not fully clarified cross-border transactions. SovereignCore v1 uses a **conservative
default**: when classification is ambiguous, the record is **in-scope** for localization and
egress controls.

A payment transaction is **in-scope** if **any** of the following match (all configurable):

| Signal | Default |
|--------|---------|
| `channel_country` | `NG` |
| `merchant_country` | `NG` |
| `terminal_country` | `NG` |
| `debtor_account_domicile` | `NG` |
| `creditor_account_domicile` | `NG` |
| `currency` | `NGN` (weak signal; used only with another signal) |

If **no signal is present** in the payload → **treat as in-scope** and log
`classification: conservative_default` in the audit ledger.

Teams may tighten rules via scope config; they may not accidentally exclude data by default.
