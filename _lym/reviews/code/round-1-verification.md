---
round: 1
entries:
  - key: weaver-batch-wait-closes-at-attempt-end
    status: closed
    finding: F1
    reason: "692b7ce99 (with a54a2f4f6, a259ef9eb, 2e488df5f): waitEnd in timingwaits.go ends a Weaver wait at the earlier of the next commit and the waiting batch's earliest later beganAt, decoded by weaverengine.ParseState; Webster's close is unchanged; TestComputeTiming's waiting-batch row asserts the literal 600s"
  - key: webster-state-path-second-derivation
    status: open
    reason: "maps to review finding F4, which is not among the findings this verification lists (the review rates it LOW), so it cannot be closed here; fd02830a6 does delete websterStateRel and calls websterengine.StateRel instead"
---
