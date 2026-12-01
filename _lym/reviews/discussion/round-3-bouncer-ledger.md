---
round: 3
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
    rounds: [2, 3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
---

Round 1 raised sixteen findings; all were answered and carry forward as resolved.

Round 2 raised the line-target gap: the record's own estimates leave the engine above 17,500 lines and fabric above 40,000.
The parent's arbiter entry kept both targets and ordered per-file cuts named in D1's rationale and the Notes.
Round 3 finds those cuts still unnamed (F2): the rationale, the Notes estimates and the Open risks have not been rewritten, and the estimates may double-count comment lines.
The gap is one key across rounds 2 and 3, now class `design` since the parent's decision is made.
