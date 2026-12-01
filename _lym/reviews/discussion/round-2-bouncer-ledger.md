---
round: 2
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
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

Round 1 raised sixteen findings, one BLOCKING.
Round 2 found every one answered, so all sixteen carry forward as resolved.

Round 2 raised one new finding, F1, BLOCKING and class `decision`.
The record's own estimates cut the engine only to about 18.1k to 20.1k lines, so fabric lands at about 39.8k to 42.3k, against targets of at most 17,500 and below 40,000.
The record leaves the gap's source to the plan and says a short landing fails the criterion.
Whether to accept reachable figures above the entry's 40,442, or keep the bar and name the cuts or the give-up, is a question about what the task is for, so it goes to the run's parent.

The review also lists MEDIUM and LOW defects it declined to raise under the incremental bar: pull's process list for the fast-forward case, detached-child attribution, the records-side weft pull's second fetch, the in-process remote URL skipping `insteadOf`, and the unnamed lock-wait hook site.
They are not ledger entries, since the review raised none of them.
