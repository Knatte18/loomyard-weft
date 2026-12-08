---
round: 2
ledger:
  - key: failed-index-build-kept
    rounds: [1]
    status: resolved
  - key: event-driven-loop-and-profile-not-built
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: not-found-retry-untested
    rounds: [1]
    status: resolved
  - key: cpu-improvement-claim-without-after-figure
    rounds: [1]
    status: resolved
  - key: stale-index-test-comments-name-retry
    rounds: [1]
    status: resolved
  - key: cross-instance-test-describes-per-repo-index
    rounds: [1]
    status: resolved
  - key: absent-sha-step-allows-a-reindex
    rounds: [1]
    status: resolved
  - key: memory-claim-omits-object-cache
    rounds: [1]
    status: resolved
  - key: unreadable-pack-dir-fails-objectless-reads
    rounds: [1]
    status: resolved
  - key: test-doc-names-removed-shared-lock
    rounds: [1]
    status: resolved
---

Round 1 found the failure path of the pack index build unsafe, the not-found retry untested,
and a set of stale test comments and change-description claims.
Round 2 confirms each resolved: a failed build is dropped and rebuilt on the next read,
a read that looked up an object over a failed build reports the index error,
and the mid-read step fails without the retry.

One key stays open: the board entry's event-driven loop and CPU profile were not built,
and the diff makes each tick's object reads cheaper through a shared go-git object store instead.
It is a `decision` finding for the parent, which ruling parent-98a71c already answers;
it does not gate convergence.
