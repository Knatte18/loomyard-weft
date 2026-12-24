---
round: 1
entries:
  - key: start-ignores-standing-adopt-hold
    status: closed
    finding: F1
    reason: "6fdb02f92: Reading.AdoptHolds is set from len(owners.Holds) > 0 in readBoard and Keeper.StartNext returns empty on it; readStanding keeps its check and both comments name the adopt hold"
  - key: hub-pause-holds-runner-in-pull-with-locks
    status: closed
    finding: F2
    reason: "6fdb02f92 and b0b6a763d: attempt.pull reads the pause before and after a.Pull, and pullPrime carries a gate whose Sleep fails a held call with ErrPullPaused, its wait ending with the 10-minute context"
---
