---
round: 1
ledger:
  - key: pusher-still-commits-against-entry
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: write-section-commit-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: fabriccore-doc-misses-leftover-commit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runcommit-doc-misses-storebolt
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: four findings, none gating. F1 (the pusher keeps commitDirty) needs the parent's ruling. F2 asks for a test assertion that the write section commits its own files. F3 and F4 are doc-comment gaps.
