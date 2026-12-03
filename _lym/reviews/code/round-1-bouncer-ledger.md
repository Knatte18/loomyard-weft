---
round: 1
ledger:
  - key: shedarbiter-doc-overstates-removal-log
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: battencli-doc-omits-strandless-hold
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two doc-accuracy findings.
F1 is the `internal/shedarbiter/doc.go` sentence that says a marker removal logs its attempt, strand and deadline.
F2 is the `internal/battencli/cli.go` package doc that leaves out the strandless-marker hold.
Both are local comment corrections whose text the finding fixes.
