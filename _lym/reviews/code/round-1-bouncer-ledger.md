---
round: 1
ledger:
  - key: snapshotreader-branchexists-unreachable
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: moved-verbs-private-handles-outside-reader
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: discard-task-branch-no-real-repo-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: takeover-landing-retry-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: localconfig-nonfiles-refstorage
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: readfields-nested-join
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: localconfig-repeated-blocks
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: doc-lock-test-sentence-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-localconfig-callers-narrowed
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: localconfig-empty-last-key-part
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised ten findings, all open.
The gating ones are the unreachable `branchExists` (BLOCKING) and the two missing real-repository tests for task-branch discard and takeover-landing retry (MEDIUM, design).
The scope finding on moved verbs that still open their own handles is MEDIUM and not gating by class.
The rest are LocalConfig edge cases, a nested join, and two wording drifts.
