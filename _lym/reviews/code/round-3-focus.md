---
round: 3
focus:
  - "internal/reedengine/listreconcile_test.go, TestListReconcilePanesLocked_MovesShellWindowStrands: does any tier-0 row answer the scripted fake tmux with a hand-written listing or failure for a case that a real tmux server can be driven into, as PATTERN-test-stand-ins forbids? Compare against how the review base's listreconcile_integration_test.go drove the failed first listing on a real server."
  - "internal/reedengine/listreconcile_integration_test.go, TestListReconcilePanesLocked_BreaksAStrandOutOfTheShellWindowOnRealTmux: after the diff, does a real-server step still reach a failed first pane listing in listReconcilePanesLocked and require its error, so that returning no error from that listing fails a test?"
  - "_lym/landing/summary.md, Measurements: where the before runs sit on a commit other than the one the decision record names for the before side, does the description state the reason for the departure?"
---

Focus targets the two open findings of round 2.
