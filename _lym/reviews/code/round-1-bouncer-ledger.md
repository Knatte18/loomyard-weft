---
round: 1
ledger:
  - key: one-slug-time-join-clash-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: one-slug-doc-overclaims-agreement
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: joinonly-doc-overstates-landing-kind
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three findings.
F1 (`one-slug-time-join-clash-untested`) is the gating one: the `joinSlug` test row covers only `mayClaim` returning false, so the clash branch is unpinned.
F2 (`one-slug-doc-overclaims-agreement`) is a doc claim of full agreement with the all-slug listing that the bounded parent walk does not guarantee.
F3 (`joinonly-doc-overstates-landing-kind`) is a one-word doc correction.
No key recurs from an earlier round.
