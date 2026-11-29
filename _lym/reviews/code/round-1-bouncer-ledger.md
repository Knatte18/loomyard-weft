---
round: 1
ledger:
  - key: parked-driver-pause-refusal-no-kind
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: dobbyruns-refusal-read-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: handback-rule-accepts-unnamed-states
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stored-handback-skips-new-rule
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refusal-field-clears-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-omits-paused-kind
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened every key above.
The gating ones are the unmarked pause refusal on the parked-driver resume route and the untested read of the persisted refusal field into the dobby's run view.
The parked-driver one is `design-wrong` because its fix changes the error the resume path returns and the envelope kind `start` and `resume` emit.
The rest are local corrections that the finding text fixes.
