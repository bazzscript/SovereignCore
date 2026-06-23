# 10 — Open Questions

> Only items **still genuinely undecided** live here. Decisions made since the initial doc pass
> are recorded in the relevant docs and in [`11-BUILD-PLAN.md`](./11-BUILD-PLAN.md) §6.

## Remaining open items

### Product / compliance

1. **Compliance Report PDF — domain validation.** Layout is locked in
   [`07-COMPLIANCE-AND-EVIDENCE.md`](./07-COMPLIANCE-AND-EVIDENCE.md) §9. *Closes when:* a
   compliance officer or CBN-facing stakeholder reviews and signs off (or we ship v1 and iterate
   from feedback).

2. **Official CBN circular PDF.** We cite press coverage until the primary document is obtained.
   *Closes when:* PDF is downloaded from CBN and quoted verbatim in [`01-PROBLEM.md`](./01-PROBLEM.md).

### Architecture

3. **Canonical event — final field names & schema versioning.** Shape is locked; exact JSON field
   names finalized in `schemas/canonical_event_v1.json` during Phase 0 implementation.

4. **OpenTimestamps / external anchoring.** Hash-chain + Ed25519 bundle signing is locked for v1.
   Optional public timestamp anchoring deferred to v1.1.

### Engines

5. **MongoDB adapter timing.** Deferred to v1.1 unless demand appears during v1 build.

### Business

6. **Commercial companion brand name.** Separate product/repo when commercial work starts. OSS
   stays Apache-2.0 and vendor-neutral. *Not blocking v1.*

7. **Future licensing posture.** Stay Apache-2.0 unless cloud-provider resale becomes a real
   threat. *Revisit only when commercial/competitive pressure exists.*

## Process note

When an item is decided, move the decision into the relevant doc and remove it here.
