---
round: 3
ledger:
    - key: narrowing-source-undefined
      rounds:
        - 1
      status: resolved
    - key: build-config-union-two-sites
      rounds:
        - 1
      status: resolved
    - key: mergerecord-overlap-no-reading
      rounds:
        - 1
      status: resolved
    - key: d6-exempt-set-misses-kind-packages
      rounds:
        - 1
        - 2
      status: resolved
    - key: test-patterns-read-by-landing-fixer-cap
      rounds:
        - 1
      status: resolved
    - key: citation-check-has-no-plan-row
      rounds:
        - 1
      status: resolved
    - key: formatter-reading-contradicts-d3
      rounds:
        - 1
      status: resolved
    - key: farm-cache-dirs-vs-langtable-imports
      rounds:
        - 1
      status: resolved
    - key: d1-bound-unstated-against-fed-guards
      rounds:
        - 1
      status: resolved
    - key: pytest-counter-running-peer-conflict
      rounds:
        - 1
      status: resolved
    - key: plan-no-change-claim-misses-new-languages
      rounds:
        - 1
      status: resolved
    - key: d3-value-handoff-misfits-farm-and-guard
      rounds:
        - 1
      status: resolved
    - key: d6-scan-bound-understated
      rounds:
        - 1
      status: resolved
    - key: open-risk-1-is-writer-choice
      rounds:
        - 1
      status: resolved
    - key: shellguard-imports-langtable-leaf-pattern
      rounds:
        - 2
      status: resolved
---
Round 1 raised 14 findings, round 2 two, round 3 none.
The last open round-1 key, the D6 exempt set, is resolved by the round-3 reviewer's grep of non-test Go files.
The round-2 BLOCKING finding on the shell guard's `internal/langtable` import is resolved by D3's admission and the declared `PATTERN-leaf-packages` text.
No key remains open.
