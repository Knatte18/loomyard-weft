---
round: 1
ledger:
  - key: comment-lint-silent-no-read
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: go-kind-sites-reached-outside-kind
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: comment-extensions-no-row-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: weaver-card-hint-aborts-report
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: impactset-exemption-why-overstates
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-comment-lint-reads-every-hub
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, none carried from an earlier round.
The one gating finding is the silent comment lint on rows without Go extras (F1).
F2 is a decision for the run's parent: accept the deferral of four go-kind sites or build their gating.
The rest are local corrections to the change description, docs, one test and one error path.
