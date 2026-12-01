---
round: 4
ledger:
  - key: d4-parsing-exception-contradicts-pattern
    rounds: [1]
    status: resolved
  - key: inprocess-config-hookspath-reads-miss-layers
    rounds: [1]
    status: resolved
  - key: fabric-engine-line-targets-do-not-fit
    rounds: [1]
    status: resolved
  - key: per-verb-git-process-attribution
    rounds: [1]
    status: resolved
  - key: d3-ownership-tokens-no-carrier
    rounds: [1]
    status: resolved
  - key: destructive-guard-misses-sideneutral-resethard
    rounds: [1]
    status: resolved
  - key: lock-interleaving-tests-no-ordering
    rounds: [1]
    status: resolved
  - key: d8-d9-criterion-forbids-guard-updates
    rounds: [1]
    status: resolved
  - key: moved-reads-escape-tempdir-guard
    rounds: [1]
    status: resolved
  - key: gitrepo-new-misses-lock-callback-handles
    rounds: [1]
    status: resolved
  - key: target-reason-inverted
    rounds: [1]
    status: resolved
  - key: pattern-fabric-core-forbids-reread
    rounds: [1]
    status: resolved
  - key: d4-status-claim-unpinned
    rounds: [1]
    status: resolved
  - key: no-refstorage-fallback-for-ref-reads
    rounds: [1]
    status: resolved
  - key: auto-mode-assumptions-understate-picks
    rounds: [1]
    status: resolved
  - key: pull-reanchor-commit-wrong-side
    rounds: [1]
    status: resolved
  - key: d1-line-targets-unreachable-by-own-sizing
    rounds: [2, 3, 4]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
---

Round 1 raised sixteen findings; all were answered and carry forward as resolved.

The line-target gap has been open since round 2: the record's own estimates leave the engine above 17,500 lines and fabric above 40,000.
The parent's arbiter entry kept both targets and ordered per-file cuts in D1's rationale and the Notes.
Rounds 3 and 4 find the body unchanged: no per-file table, and the Open risks still defer the source of the gap to the plan.
Round 4's F3 re-measured the engine at 34,584 lines and confirmed the support log's floor of about 18,260 lines.
It offers two choices: accept the reachable figures, or name the kept behaviour that gives way.
