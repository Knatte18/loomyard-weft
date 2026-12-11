---
round: 1
ledger:
  - key: builder-call-cap-exceeded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: squash-rules-in-engine-not-fabriccore
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: squash-result-lacks-mutation-record
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: fabric-core-background-destroy-only
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: board-note-two-labels
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: housekeeping-lines-left-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: important-doc-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: skip-switch-false-nothing-to-fold
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: baseline-refusal-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: switch-test-names-no-file
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: wrong-background-section-cited
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: nil-seam-branches-unreachable
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: detached-head-branch-unreachable
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: commitapart-must-make-m1
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: gitrepo-doc-no-write-list
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so there is no prior ledger. The review raised 15 findings, F1 to F15, and each is open under one key. F1 to F3 are BLOCKING:

- **F1:** the builder-call cap.
- **F2:** the squash rules sit in the engine rather than fabriccore.
- **F3:** the mutation record is missing.

F2 is the only fix that changes the design, because it adds a fabriccore rule. The others are local corrections whose text the findings already fix.
