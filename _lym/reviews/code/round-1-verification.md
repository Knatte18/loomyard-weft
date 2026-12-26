---
round: 1
entries:
  - key: test-hand-writes-board-record
    status: closed
    finding: F1
    reason: "96be2516a replaces the hand-written board.json in internal/loomcli/recordsfamily_beam_test.go with UpsertTask, ApproveGoal and SetOwners, keeping both key assertions; tier 1 passes."
  - key: startgoal-test-fakes-other-modules
    status: closed
    finding: F2
    reason: "96be2516a runs TestStartGoal at tier 1 on a hubforge hub with the real board, MarkBeam, configengine.Set and the hubStartGoalDeps Project, Marked and SetOff closures, recording only the process seams (SetOwners passes through); tier 1 passes."
---
