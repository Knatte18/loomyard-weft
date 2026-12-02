---
round: 1
ledger:
  - key: verifysource-doc-says-pawl-finalize-narrows
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: narrowing-helper-test-rows-repeat-public-surface-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round and has no prior ledger.
F1 maps to the stale `verifySource` doc line; F2 maps to the two redundant rows in `TestFinalize_ChangeTrustsNarrowing`.
Both are local corrections whose text the review fixes.
