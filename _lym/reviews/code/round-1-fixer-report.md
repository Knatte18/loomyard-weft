---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1: `_lym/landing/summary.md` now reads `**Door:** one-way`. `lym loom validate-description` passes. The file is a run record, so it is in no commit of mine.
- F2: `internal/shedadapters/sessionusage.go`: when the main transcript has no usage, the record's model comes from the forks' messages; the `RecordSessionUsage` doc says so.
- F3: `internal/shedrun/usage.go`: `SubagentRole` gives `fork` or `subagent` for a session with no role; its doc says so.
- F4: `internal/reportcli/cost.go`: re-wrapped the uneven help line.
- Self-check follow-up to F3: added the role-less case to `docs/overview.md`, `internal/reportengine/doc.go`, the `lym report cost` help, the `RecordSessionUsage` doc and the change description.
  The help paragraph was re-wrapped again around the added words.

No test was added or changed, since no finding is a coverage gap, so nothing was red-checked.
The gate passed on the changed packages, and the comment lint passed.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency: LOW, other descriptions of the fork role did not cover a session with no role — fixed.

## Disputed

## Deferred

## Rulings
