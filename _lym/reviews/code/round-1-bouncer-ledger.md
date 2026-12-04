---
round: 1
ledger:
  - key: subgid-lookup-keyed-by-gid
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-only-lymbin
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: startrootfarm-doc-overstates-run-ids
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists.
All three findings are local corrections whose text the review fixes: the subgid row's key, the blast radius word, and one doc sentence.
