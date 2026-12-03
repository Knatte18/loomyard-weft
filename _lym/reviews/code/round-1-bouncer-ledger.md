---
round: 1
ledger:
  - key: add-lockdir-restore-extra-mutation-entry
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: no-test-branch-delete-gate-refusal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-records-prune-ends-removal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: add-branch-resolve-ignores-skip-flags
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: moved-verbs-keep-steps-structs
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: doc-overstates-destructive-runner-location
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: destructive-guard-reason-names-moved-call
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: narrow-failed-pair-prune-test
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: executor-header-misstates-contents
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened the ledger.
The one gating item is the missing test of a branch-delete gate refusal.
The other open items are behaviour differences from the base (add's lock-directory restore record, add's branch resolve under skip flags, a removal ending on a failed records prune),
leftover steps structs, and stale or overstated comment and test text.
