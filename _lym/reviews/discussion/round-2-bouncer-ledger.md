---
round: 2
ledger:
  - key: d6-fold-setenv-serial-steps
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-serial-bound-no-measurement
    rounds: [1]
    status: resolved
  - key: d4-queue-test-count-sixteen-vs-fourteen
    rounds: [1]
    status: resolved
  - key: d2-landing-behind-origin-no-kept-step
    rounds: [1]
    status: resolved
  - key: d11-tasks-1-2-no-call-for-6s-bound
    rounds: [1]
    status: resolved
  - key: d7-stencil-cache-scope-too-broad
    rounds: [1]
    status: resolved
  - key: d1-overlap-rule-source-and-other-hubs
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d6-fold-cuts-no-step-vs-loomcore-moves
    rounds: [1]
    status: resolved
  - key: d4-failed-entry-removal-lost
    rounds: [1]
    status: resolved
---

Round 1 opened nine keys. Round 2 resolves seven of them: D6's 1 s serial bound now has its `-run` measurement and acceptance check, D4 counts fourteen queue and index-row tests, D5 names a kept step for a landing held back behind origin, D11 gives tasks 1 and 2 their own tier1 call, D7's stencil cache covers only tier1 and tier2 hubs, D6's fold-cut statement agrees with the moves to internal/loomcore, and the failed entry removal is a step of D4's lone landing flow.

Two keys stay open.
`d6-fold-setenv-serial-steps` (round 2 F1, design, MEDIUM) moved on: D6 now runs each `t.Setenv` step as its own serial top-level test of at most 1 s.
But nothing bounds their sum against D1's 12 s, D1's rationale names only the longest test as the wall-time floor, the clause "the package pays their sum either way" is false, and the serial times stay unmeasured behind a fourth Open risks bullet that hands downstream a halt.
`d1-overlap-rule-source-and-other-hubs` (round 2 F2, design, LOW) also moved on. The records are now named, but a run record is written only when its run ends, so a live run is invisible. The `-run` alone calls carry neither the overlap rule nor the load rule, and D11 names only the overlap rule.
