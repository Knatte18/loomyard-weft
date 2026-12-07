---
round: 1
focus:
  - "`attemptPush` and `pushUntilLevel` in `internal/runpusher/run.go`: a guard error wrapping `ErrRescueOwed` returns before any push. Settle whether commits on the pair's other, undiverged branch, parent-step work and the landing tips of a beam pair still reach origin while one side is being rescued."
  - "`stopReason` and `movedPastSides` in `internal/loomcli/prepush.go`: settle which origin states and combinations (diverged, rewound, rewritten, gone, ended, detached code worktree, a shared or parent branch stopped together with an own branch) end in a rescue, a pause with the push going on, or neither, and whether every local commit reaches origin in each, including a pause that is owed but never made."
  - "`rescueRunTips` and `PushRescue`: trace the rescue branch's life across attempts, ledger writes and ledger forgetting or removal. Check whether a rescue name is lost or reused wrongly, whether alarms repeat or go missing, whether a failed or partial push or ledger update is handled, and whether an unchanged tip, a single-repository hub's records namespace and a name collision work."
  - "When the pusher ends or is never started while a branch is still diverged (level-with-origin test, `CheckStop`, `PairRefusalStands`, `TargetRefused`, `beamPair`, a refused push of the branch recorded between check and push): does a later commit still get a pusher that rescues it?"
  - "The decision record's last work item, that every place a pusher declines to push keeps pushing or keeps the commits on origin another way: check each claim in the change description's list against the code, above all the Bolt hold, hand-over mark, other-machine ownership, gone worktree, beam pair and other refusal classes."
  - "`pauserecord.SetGateExemptAll` in `internal/loomcli/pusher.go` and the `readPause` change in `internal/runpusher/start.go`: what else in the pusher process passes the pause gate now, and which other callers of the pause state or of `RefusedPushStands` see a changed meaning."
  - "The orch alarm against the answer key: does the posted line name the rescue branch and a way to settle that works for each stop kind, given that the run is not paused and the reused way-forward text may assume it is?"
  - "Test coverage of the rescue path end to end (kept current on a later attempt, new branch after a second rewrite, pusher not stopped), and whether any assertion in the changed tests was loosened."
---

Seed focus from the decision record, the commit messages, the change description and the non-test diff.
