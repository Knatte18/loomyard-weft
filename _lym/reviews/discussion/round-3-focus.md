---
round: 3
focus:
  - "decision-record.md D2, its Open risks and the sequence acceptance criterion: does each extraction's named pin reach the decision it pins? Check the dead-holder reclaim (reclaimDeadNameLocked, internal/reedengine/strand.go, called from AddStrand; TestAddStrand_ReclaimsADeadHoldersName in strand_integration_test.go), the generation classification (adoptPaneGenerationLocked; answerGenerations in generation_test.go), the strand-window target (fake defaults in faketmux_test.go) and pruneWindowGroups (ownwindow.go). Is any fact the code already answers still left to Plan?"
  - "decision-record.md D2 and Acceptance criteria: do the statements about what the tmuxrec replays pin, and on which paths, match internal/testkit/tmuxrec/tmuxrec.go and the recorded scenarios?"
  - "decision-record.md D6 and D7: does every fault that meets D7's critical definition appear in its list and have a kept destination? Check TestSmokeOrphanSession's subtests in internal/reedcli/smoke_staterecovery_test.go and DownInOneWorktreeLeavesSiblingSessionAlive in internal/reedcli/smoke_teardown_test.go."
  - "decision-record.md D5 and D6: does the serial rule cover all process-wide state the merged tests change, including logger capture (internal/reedcli/placewindowchild_integration_test.go, TestEnsureShellWindow in internal/reedengine/windoworder_test.go) and any logger sink directory reset?"
  - "decision-record.md D4: is the stated scope of tmux key bindings and -s and -g options pinned, and are reed's boot writes tied to their code sites (bindings.go, lifecycle.go, tmuxconf.go in internal/reedengine)?"
---
Each entry covers a part of the record that the next fix is expected to rewrite.
