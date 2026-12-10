---
round: 1
focus:
  - "internal/loomcli/parentpush_integration_test.go: the fold dropped scenarios the old tests walked (a board origin refusing pushes and the done write's retry, a landing recorded again, a beam run held or dropped while owned elsewhere, a failed hand-over made again, a beam parent held whole). Settle whether each dropped scenario is a decision that runpusher's TestDecideParentPush and TestRun really pin, as commit 5188d8cfb claims, or a seam over real git that now has no test."
  - "internal/loomcli/smoke_helpers_test.go waitForFixtureProcessesToExit: settle whether matching the pusher verb in any process's argv can kill a process that is not a verb-started pusher, whether a killed pusher still counts toward the 'only processes left are ones already killed' failure rule, and whether the doc comment matches the loop's behaviour."
  - "internal/loomcli/fixtureprocesses_integration_linux_test.go: settle whether the APusherAtOnce row would fail if the at-once kill were removed (the elapsed check runs against a one-minute patience), and whether the stdin pipe handling from fa47543c2 holds in both rows."
  - "Shared-hub steps in subjects_integration_test.go, wiring_publish_integration_test.go, notifystamp_integration_test.go and discussionrecord_integration_test.go: settle whether each step resets or isolates the state an earlier step leaves, so each step still asserts what its old standalone test asserted and no step passes only because of an earlier one's leftovers."
  - "startpusher_test.go was deleted and its check moved into wiring_publish_integration_test.go as a step; runshub_helper_test.go dropped two start states. Settle that the moved check keeps its assertions and that no remaining caller needs a removed start state."
  - "The goal's Measure asks for before and after tier1 figures (two calls a side, package alone, gate status read before each) in the change description; no commit message carries them. Settle whether the measurement was taken and recorded, and whether the README and report outcome lines overstate what was done."
---

The decision record is the answer key; it has no Rulings section, so nothing is pre-settled.
The diff is test-only plus two research outcome lines, so the weight falls on whether the merged and folded tests still check what the removed ones did.
