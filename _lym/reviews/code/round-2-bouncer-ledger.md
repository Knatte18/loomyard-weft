---
round: 2
ledger:
  - key: severe-memory-wiped-without-end-event
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: stall-line-to-orch-not-retried
    rounds: [1]
    status: resolved
  - key: absent-orch-strand-blocks-chase-and-post
    rounds: [1]
    status: resolved
  - key: open-question-stall-not-built
    rounds: [1]
    status: resolved
  - key: orch-role-notices-omit-dobby-lines
    rounds: [1]
    status: resolved
  - key: severe-failing-seams-and-lifetime-untested
    rounds: [1]
    status: resolved
  - key: merge-danger-understated
    rounds: [1]
    status: resolved
  - key: driver-stall-matched-by-row-alone
    rounds: [1]
    status: resolved
  - key: reach-warning-latch-kept-when-autonomy-off
    rounds: [1]
    status: resolved
  - key: severe-prefix-declared-twice
    rounds: [1]
    status: resolved
  - key: beamcli-severe-wiring-untested
    rounds: [1]
    status: resolved
  - key: relay-mention-branches-untested
    rounds: [1]
    status: resolved
  - key: child-halt-assignment-untested
    rounds: [1]
    status: resolved
---

Round 2 resolved every round-1 key but the lifetime of the dobby's severe memory.
That memory now survives paused listings, cancel markers and failed reads, and a stall recorded before a pause counts from the lift.
What remains is a stall that first opens under a pause: nothing records it while covered,
so the lift builds it with its old start time and chases it early.
The review reports an early chase and no repeated post, and lowered it from BLOCKING to MEDIUM.
Its proposed fix gives the persisted memory its own pause record.
