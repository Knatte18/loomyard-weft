---
round: 2
focus:
  - "internal/reedengine/serverpanes_integration_test.go, TestListServerPanes_ReadsAServerThatIsNotRunningAsNoPane: does the row that kills its server wait until the killed server reads as no server before listing panes, so a dying server cannot fail the listing?"
  - "internal/reedengine/windoworder_test.go, TestEnsureShellWindow set-option loop, and windoworder.go where the shell-check-failed option is set: would a revert of the set path's -t target to the bare session target fail a test, with the set argv's -t value checked against the exact session-window target?"
  - "internal/reedengine/serverpanes_integration_test.go, TestListServerPanes_ReadsEachStrandsLivenessFromOneListing: does each shell-only pane wait for its start shell to be the foreground command before the listing?"
  - "internal/reedengine/window_integration_test.go and window_test.go: is the gone-window read-back case of OpenWindow still exercised on every run, and is the no-session case held by the broad OpenWindow table rather than a separate top-level test?"
  - "internal/reedengine/listreconcile_integration_test.go, TestListReconcilePanesLocked_MovesShellWindowStrandsOnRealTmux: is the order of the break-pane moves still asserted, and if the comparison is sorted, does a commit in the review range carry a Loosened-Check trailer naming it with a measured cause?"
  - "internal/reedengine/overlay_integration_test.go, TestReapSessionPanes_RealTmux: does a subtest remain that another test in the file already covers (the absent-session error of reapSessionPanes)?"
  - "File headers of the moved reedengine test files (remotecontrol, tmuxconf, follow, ownwindow, strand, selvagepane, spawn) and the change description's claims about deleted cases and the tier of the probe call-order test: does each header and claim match what the diff leaves?"
---

The focus lists where round 1 found gaps, so the reviewer checks that the code now holds, besides a full read of the range.
