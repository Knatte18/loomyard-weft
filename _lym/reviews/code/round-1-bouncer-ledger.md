---
round: 1
ledger:
  - key: cmd-case-only-rename-keeps-old-name
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shared-shortname-two-cmd-launchers
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-says-tests-not-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: machinecli-doc-names-other-symbol
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: subtest-name-omits-full-name-check
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: hubregistry-doc-omits-hub-name
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (F1 to F6 in ledger order): the reviewer found that the diff makes the requested change.
What remains is two rare cases in the desktop launcher's `Add` and four text corrections.
The reviewer reports passing tier0 and tier1 runs; nothing was tried on a Windows desktop.
One rejected item (an unreadable launcher file stopping `Add`, `Remove` and `Shortnames`) is not carried as a key.
