---
round: 1
ledger:
  - key: peer-rerun-unmovable-skips-fail-as-code
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-lost-mid-run-no-peer-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: first-attempt-farm-skips-dropped
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: move-line-names-wrong-host
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-release-wait-passage-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-crash-repeat-omits-finalize
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-rerun-sentence-lost-subject
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: comments-describe-old-wait-and-farm-first
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the change does what the task asks, with eight findings open (F1 to F8, in ledger order).
The one gating finding is the peer rerun that passes with skips it cannot move, which should go on to run on this machine.
The farm loss in the middle of a run with no peer left, the case the task was filed for, has no test.
The rest are dropped skips, one wrong output line, three doc passages and stale comments.
