---
round: 1
ledger:
  - key: git-log-parse-inherits-show-signature
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: boundary-bullet-limits-local-git-reads
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-speed-claims-lack-before-after
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: uncommitted-edit-exclusion-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: record-history-cut-test-computes-expected
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unlicensed-session-name-test-change
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, none BLOCKING.
The one gating finding is that the new git-backed history reads parse `git log` output under the user's `log.showSignature` setting.
The rest concern the new pattern bullet's wording, the change description's speed figures and blast radius,
two test gaps, and a test change in an unrelated package that awaits the run's parent.
