---
round: 2
entries:
  - key: card5-replayer-rows-in-parallel-group
    status: closed
    finding: F21
    reason: "No fix commit exists (the plan edit is uncommitted in the weft worktree); card 5 lines 36-39 run the replaced-replayer pulls as one serial subtest outside the parallel group, steps in runInOrder order, log captured on its own t, with the registry and logger comment."
---
