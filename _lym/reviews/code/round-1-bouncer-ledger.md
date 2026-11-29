---
round: 1
ledger:
  - key: loop-restep-multiplies-driver-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: error-stop-reads-blocked-halt-cause
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: claim-push-refused-wrap-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fixer-spawn-failure-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: claim-push-refused-wraps-too-much
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lookalike-rows-miss-classes
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-board-sync-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: batten-boardsync-wiring-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: burlerfix-gate-attempts-cause-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: status-spec-lacks-stuck-cause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: failed-sync-quotes-restep-rule
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 opens every key.
The gating ones concern the driver's retry bound against the loop's own transient re-step,
the classing of an error stop at a blocked run, and missing tests for the claim-push wrap and the fixer spawn failures.
The rest are narrower test gaps, the change description's merge-danger lines, the status spec and one report wording.
