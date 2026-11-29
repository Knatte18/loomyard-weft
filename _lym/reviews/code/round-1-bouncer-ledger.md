---
round: 1
ledger:
    - key: hand-over-counted-as-halt
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: precondition-unmet-halt-points-at-earlier-entry
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: ensure-tracked-drops-escalation-class
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: refused-attempt-opens-second-identity
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: batten-notices-drop-halt-stamps
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: driver-tests-reach-only-unnamed-class
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: budget-escalation-seam-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: wake-restores-no-bound-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: timing-report-matches-opened-record
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stamp-and-key-tests-derive-from-code
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stop-record-failure-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: admitted-budget-escalation-classed-as-review
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unreadable-stop-record-double-counts
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: merge-danger-blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: halt-key-joins-more-than-entry-exports
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every entry is new.
The open defects cluster in stop identity and classification in `sheddriver`: which stops count, which history entry takes the facts, and which class a taken-over or re-opened stop keeps.
The rest are batten's notice path, missing tests, the timing report's record matching and the change description.
