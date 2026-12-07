---
round: 1
ledger:
  - key: ended-run-replayed-over-changed-tree
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: green-pass-recorded-after-uncommitted-edit
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: tree-line-wrong-when-copy-fails
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: missing-tree-record-reads-as-changed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: package-doc-omits-restart-flag
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: restart-flag-text-overstates-tree-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: polling-stencils-omit-earlier-tree-result
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised the first findings.
The two MEDIUM ones concern what a poll after an edit may answer or record:
a stale exit code from an ended run, and a green record for a tree whose content the run did not test.
The rest are a replay message, a missing tree record, and help, package doc and stencil wording.
