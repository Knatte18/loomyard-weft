---
round: 1
ledger:
  - key: d4-parsing-exception-contradicts-pattern
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: inprocess-config-hookspath-reads-miss-layers
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: fabric-engine-line-targets-do-not-fit
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: per-verb-git-process-attribution
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d3-ownership-tokens-no-carrier
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: destructive-guard-misses-sideneutral-resethard
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: lock-interleaving-tests-no-ordering
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-d9-criterion-forbids-guard-updates
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: moved-reads-escape-tempdir-guard
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gitrepo-new-misses-lock-callback-handles
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: target-reason-inverted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-fabric-core-forbids-reread
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d4-status-claim-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-refstorage-fallback-for-ref-reads
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: auto-mode-assumptions-understate-picks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pull-reanchor-commit-wrong-side
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists and no key recurs.
The review raised sixteen findings, F1 to F16, in the order of the keys above.
The one BLOCKING finding is D4's parsing exception against the declared PATTERN text.
The gating `design` findings at MEDIUM are the config and hooks-path scope, the per-call process attribution, the side-neutral `ResetHard` guard gap and the unordered lock tests.
The remaining MEDIUM findings, the line-target mismatch and the ownership-token carrier, are `consistency`.
