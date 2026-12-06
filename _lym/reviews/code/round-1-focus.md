---
round: 1
focus:
  - "Coverage kept: the old tier2 tests the diff deletes or shrinks in `internal/reedengine/*_integration_test.go` and `internal/reedcli/*_test.go` (ownwindow, windoworder, bindings, follow, tmuxconf, smoke_lifecycle, smoke_staterecovery, watchdog). For each assertion removed, does a tier0 row or a remaining tier2 test pin the same behaviour no looser? The commit range carries no `Loosened-Check:` trailer."
  - "The new tier0 files (`ownwindowplan_test.go`, `windoworderplan_test.go`, `attachplan_test.go`, `bindingsplan_oplock_test.go`, `lifecycleplan_test.go`, `strandplan_test.go`) and the grown `*_test.go` files: do any expected values come from the code under test or the same formula, and do any rows duplicate an existing test's coverage?"
  - "Merged tier2 tests: does each broad test still check what its name and doc comment state, and does parallelising them on shared rigs or hub copies leave any test order-dependent, racy, or reliant on state another test changes?"
  - "Seams in production code: `reedCLI.watchdogSinkDir` in `internal/reedcli/cli.go` and `watchdog.go`, and `logColdAddAttribution` in `internal/reedengine/strand.go`. Is the production default unchanged, and is the debug-log smoke's child-only `LYM_REED_DEBUG` still reaching the daemon's log as before?"
  - "The change description's figures and claims against the diff: test counts before and after, the tier2 times given as 42–54 s and 27–28 s, the 15 s target against reedcli tier2 at about 21 s, and the claim that the serial phase went from 16.9 s to 1.3 s. Does each carry before and after figures from the current code, and does the stated cause (CPU contention) match what the diff changed?"
  - "The dropped assertion the description admits (the viewer ends on the newest relaunched own window after Resume): is a real-tmux or tier0 test still pinning it? Also check the three tests left serial for the global state they say they set."
  - "The research docs edit (`docs/research/README.md`, the remeasure `report.md`): does it match what the diff did, and does any repository document the diff adds or changes name the tooling that wrote the change?"
---

Reviewed against the board entry alone, the decision record's `## Goal`, since its other sections are empty.
The entry asks for tier0 table tests of the decisions, few broad tier2 tests, full coverage kept, and before and after figures in the change description.
