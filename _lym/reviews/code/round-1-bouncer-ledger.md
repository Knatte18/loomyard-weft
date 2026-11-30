---
round: 1
ledger:
  - key: checklist-drivewait-read-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-network-wait-checklist-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-push-lock-wait-length
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: push-lock-waiting-link-order-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: push-lock-record-start-time-unchecked
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: status-spec-note-sources-miss-push-lock
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.

Three findings are test gaps: the checklist poll's DriveWait reading, the push lock link's place in the Waiting hook chain, and the record's start time.
Three are text that disagrees with the code: two claims in the change description and one source list in `loom-status-spec.md`.
None says the design is wrong.
