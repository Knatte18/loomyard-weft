---
round: 1
ledger:
  - key: ask-exemption-spans-all-judge-spawns
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: colliding-ask-number-exempts-non-judge-report
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: undecodable-ask-copy-bare-error
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: snapshot-ask-copy-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pre-change-snapshot-still-halts
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: seeded-record-report-path-rewrite-halts
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: package-doc-misstates-snapshot-exemption
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: judge-parent-doc-omits-snapshot-reader
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised its findings against the judge guard's exemption for kept parent-review ask copies.
The open problems are the exemption's bound (which spawn's asks and which report copies it admits),
its failure paths (undecodable copy, snapshot without the copy, rewritten report paths),
the missing test of the snapshot copy, and two doc comments that lag the code.
