---
round: 1
ledger:
  - key: child-anchor-record-across-parent-move-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: unset-seam-refusals-of-push-takeover-origin-read-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: origin-reconcile-under-prime-run-lock-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: shortname-record-own-commit-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: lock-wait-step-failure-leaves-parent-lock-held
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pruned-tracking-ref-row-dropped
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: bypass-push-step-proves-records-side-only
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
  - key: teardown-lock-step-name-says-push-waits
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: unreachable-origin-text-check-cannot-fail
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 (first round): 10 findings, none BLOCKING, four MEDIUM, all four `scope`. The review reports that the cut does what the record asks and that a tier1 run of `internal/fabriccli` at HEAD passed.

The MEDIUM findings are deleted checks that no kept test holds: a child's anchor record across a parent's move, unset-seam refusals, the origin reconcile under the prime's held run lock, and the shortname record's own commit. The rest are two weak or fragile test steps, one dropped row, one vacuous text check, one misleading step name and an overstated change description.

Converged under the decision rule; every entry is open for the fixer.
