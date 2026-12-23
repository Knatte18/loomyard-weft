---
round: 1
ledger:
  - key: secret-check-counts-parent-merge-files
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: recipe-spec-still-describes-implementer-setting
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: driver-guide-names-removed-record-batch
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: webster-vocabulary-left-in-comments-and-runtime-texts
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: failed-strand-stop-hides-secret-cause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tree-and-head-checks-precede-secret-check
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: batcher-start-base-left-without-caller
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: description-does-not-name-unrun-tests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: description-misstates-parseverifyfailures-and-gate-key-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gitreads-error-prefix-missing-space
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: prompt-test-removes-deleted-stencils
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: weaver-template-comment-spacing
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: registry-pattern-missing-blank-line
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised 13 findings, none BLOCKING.
The review reports that the removal itself does what the record asks.
The one gating finding is the secret file check's commit range, which takes in the parent branch's commits when a clean parent merge lies inside it; its fix changes the signature of the added-files reads.
The rest are two other faults in how the secret check is ordered and reported, texts and code that the removal left stale, inaccuracies in the change description, and small formatting slips.
