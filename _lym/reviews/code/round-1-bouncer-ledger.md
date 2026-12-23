---
round: 1
ledger:
  - key: walks-lost-lock-phase-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: sweep-unread-names-and-layout-stops-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: clone-invalid-shortname-refusal-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: loosened-check-lines-lack-measured-cause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: wiring-unresolved-target-stop-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: adopt-code-worktree-half-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: walkflow-keeps-failed-read-phase-and-hides-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: change-description-overstates-cover
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (F1 to F8, in ledger order): the trimming follows D7, and the findings are guards it took with it.
Some rows that alone guarded a refusal or a record are gone, and the walks moved to the shared driver lost their lock checks.
The review traced faults by reading and injected none, so the proposed rows and checks are not yet shown to fail on a fault.

The loosened-check key is deferred by its own fix to the run's parent: the removals stay, and the parent decides whether D7 and the change description justify them.
