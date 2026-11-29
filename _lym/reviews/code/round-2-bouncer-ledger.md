---
round: 2
ledger:
  - key: merge-target-fetch-under-weft-write-lock
    rounds: [1]
    status: resolved
  - key: lock-order-flip-deadlock-with-base-binaries
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: decision-add-one-second-return-not-shown
    rounds: [1]
    status: resolved
  - key: no-before-after-step-timings
    rounds: [1]
    status: resolved
  - key: weft-replay-lock-order-untested
    rounds: [1]
    status: resolved
  - key: retry-write-lock-release-before-push-untested
    rounds: [1]
    status: resolved
  - key: retry-fetch-failure-preempts-deferral-undocumented
    rounds: [1]
    status: resolved
  - key: bolt-retry-fetch-first-order-untested
    rounds: [1]
    status: resolved
---

Round 1 raised a lock-scope gap in the merge flow, a mixed-binary deadlock question, an unshown and unmeasured `decision add` timing,
missing tests for the new lock orders and releases, and an incomplete doc comment.

Round 2 reports all of these resolved except the deadlock.
A process built at the review base takes the write lock and then waits on the push lock,
while this tree takes them in the opposite order, and both waits are unbounded, on the board and on the weft.
The parent ruled it in scope, and the code and the Merge danger section have not yet changed for it.
Its class moved from `decision` in round 1 to `design` in round 2.
