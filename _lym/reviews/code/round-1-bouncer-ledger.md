---
round: 1
ledger:
  - key: suspect-rules-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: mid-merge-step-cannot-fail
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: classify-violation-real-git-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failing-verify-gate-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: loosened-check-dropped-assertions
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: accept-audit-batch-choices-not-in-core
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: batcher-selection-own-hub
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: tented-no-broker-assertion-weak
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-test-file-headers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: inventory-row-wrong-test-file
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the reviewer found the production moves behaviour-preserving and ran no test or build.
All findings concern lost or weak coverage and stale text.

The four gating items are missing or ineffective tests for suspect-evidence rules, the mid-merge guard, violation severity over real worktrees, and the failing verify path.
The dropped-assertions item is a decision left to the run's parent.
It asks whether to accept the loss or to name assertions a kept test must restore.
