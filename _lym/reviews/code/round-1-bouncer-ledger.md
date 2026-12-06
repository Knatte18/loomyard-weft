---
round: 1
ledger:
  - key: source-key-stale-after-edit-during-build
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: farm-source-key-never-repeats
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: git-status-once-claim-overreaches-farm-call
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: prebuild-scenario-test-loosened-without-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: failed-tree-identity-rewrite-keeps-pre-fixer-identity
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: prebuilt-store-docs-omit-source-index-entries
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first review; no earlier ledger exists.
Two design findings at MEDIUM gate the round.
The source key is read before `go build` and indexed unchecked after it (F1).
The farm stamp never hits the index because `go env` carries per-run paths (F2).
The remaining four are local: a too-wide `git status once` claim (F3), a widened test filter without a `Loosened-Check:` trailer (F4),
a failed tree-identity rewrite that leaves the pre-fixer identity (F5), and store docs that omit the source index entries (F6).
