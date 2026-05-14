# IP-XXX: Title

| Field   | Value                            |
| ------- | -------------------------------- |
| ID      | IP-XXX                           |
| Title   | Short descriptive title          |
| Status  | Draft                            |
| Created | YYYY-MM-DD                       |
| Updated | YYYY-MM-DD                       |
| Author  | Your Name                        |
| Depends | IP-YYY (or none)                 |
| Target  | Component, package, or repo path |

---

## Overview

- **Problem:** What gap or pain does this IP address?
- **Solution:** What approach are you taking?
- **Key benefits:** 2–4 bullets of what this unlocks.

## Architecture

For refactors, show **before** and **after**. For new features, show the **target state** and the **data flow**.

```
Current ────►  Refactor / Build  ────►  Target
```

Replace the placeholder with a small ASCII diagram. One picture per IP is enough.

---

## Task Tracker

Task IDs follow `XXX-PPTT` — `XXX` = IP number, `PP` = phase, `TT` = task within the phase.

| Task ID  | Description       | Depends On | Status  |
| -------- | ----------------- | ---------- | ------- |
| XXX-0001 | Foundation        | —          | Pending |
| XXX-0101 | First core task   | XXX-0001   | Pending |
| XXX-0102 | Second core task  | XXX-0101   | Pending |
| XXX-0201 | Integration test  | XXX-0102   | Pending |
| XXX-0301 | Docs / references | XXX-0201   | Pending |

Status values: **Pending**, **In Progress**, **Done**, **Superseded** (strike through: `~~XXX-YYYY~~`).

---

## Phases

Every phase has the same four pieces.

### Phase 0 — Foundation

- **Goal:** what this phase delivers (one sentence).
- **Tasks:** `XXX-0001`, `XXX-0002`.
- **Test first:** one test that fails until the phase ships.
- **Checkpoint:** what proves the phase is done. Examples: tests green, lint clean, type-check passes, manual smoke test of `<feature>`.

### Phase 1 — Core Implementation

- **Goal:** …
- **Tasks:** `XXX-0101`, `XXX-0102`, `XXX-0103`.
- **Test first:** …
- **Checkpoint:** …

### Phase 2 — Integration

- **Goal:** verify the new code works at every real boundary it crosses (persistence, network, file, IPC, public type).
- **Tasks:** producer-side test, consumer-side test, round-trip test through real I/O.
- **Checkpoint:** integration tests green; no mock at the contract layer.

### Phase 3 — Documentation

- **Goal:** update reference docs and pattern guides that this IP touches.
- **Tasks:** identify affected docs, update them, verify each field against the source.
- **Checkpoint:** docs match what shipped.

---

## ADRs

Only add an ADR when there were **two viable options** and a non-obvious choice between them. Single-option decisions don't need an ADR; just write a one-line note in the relevant section.

### ADR-XXX-01: {Decision Title}

- **Decision:** what was chosen.
- **Context:** what forced the choice.
- **Options:**
  - **Option A** — description. Why rejected.
  - **Option B (chosen)** — description.
- **Rationale:** the synthesis — why B won.
- **Consequences:** what this decision will require downstream.

---

## Files to Implement

```
src/
└── feature/
    ├── feature.types.ts
    ├── feature.service.ts
    └── feature.adapter.ts

tests/
├── unit/feature/
│   └── feature.service.test.ts
└── integration/feature/
    ├── feature-producer.integration.test.ts
    ├── feature-consumer.integration.test.ts
    └── feature-roundtrip.integration.test.ts

Total: N implementation files + M test files
```

---

## Open Questions

- [ ] Anything you don't know yet. Resolve before closing the IP.

---

## Retrospective

Fill this in after the IP ships.

- **Delivered:** one sentence on what shipped.
- **Deviations:** what changed from the plan and why.
- **Lessons learned:** what survives this IP into the next one.

---

## References

- Related IPs, prior art, external docs.
