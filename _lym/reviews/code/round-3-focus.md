---
round: 3
focus:
  - "In internal/boardengine/runlock_test.go and internal/battencli/cancelflow_integration_test.go: is the refusal of a draft on an entry whose status was cleared while its run is unfinished tested through the real read in internal/hubboard/rununfinished.go, with no hand-written answer in the RunUnfinished seam that internal/hubboard/layoutseams.go fills (PATTERN-test-stand-ins), and does that test fail when the seam is not filled?"
  - "A draft pushed by another machine before the Worktree-Create row's second claim: does claimBoardEntry (internal/battencli/owner.go), through SetOwners and planOwnerWrite (internal/boardengine/ownerplan.go), leave the draft standing and refuse the row, and does the halted-status write that follows in battenCommitStatusDeps (internal/battencli/commitstatus.go) leave it standing too? Do draft beam projects and the other rows' status writes behave as before?"
  - "RunDraftError.Error and its doc comment in internal/boardengine/runlock.go: for each entry state that reaches the refusal (a run status, a cleared status, another word), is what the text says about the cancel and the entry's status afterwards true, given that clearRunClaim in internal/battencli/cancelcmd.go writes a draft only over a run status?"
---
The entries cover the test of the cleared-status refusal, the second claim against a draft from another machine, and the wording of the draft refusal.
