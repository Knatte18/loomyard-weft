---
round: 1
ledger:
  - key: status-commit-empty-record-dir-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: removed-rows-without-loosened-check-trailer
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: inventory-row-lists-resume-test
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: planglyph-fixture-stray-blank-lines
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 found no defect in production code.
The open items are one lost test case in `loomcli` (empty record directories in the status commit's pathspec), rows removed from kept `loomcli` tests with no Loosened-Check trailer, one stale inventory cell and stray blank lines in `planglyph` tests.
The round left the check of deleted assertions against their named cover largely undone.
