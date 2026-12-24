---
round: 2
focus:
  - "internal/boardengine/runlock.go, checkRunDrafts and its caller boardCriticalSectionRollingBack: the check reads the loaded board status. Can a set-status to draft still answer ok while a run goes on, for example after the run status was cleared with null or replaced by another word? If the diff reads the run's own status to decide, check how internal/hubboard/layoutseams.go resolves it from the prime, a task worktree and a beam worktree, and what a missing or unreadable status file answers."
  - "internal/boardengine/runlock.go, RunDraftError: for each state of a run (claimed but with no pair yet, halted at Worktree-Create, running with a pair, no run status on the entry), does every way forward the message names work? lym tender pause needs the run's pair (internal/tendercli/cli.go); lym batten cancel runs from the hub's prime worktree. Do the Error doc comment and internal/boardengine/doc.go agree with the message?"
  - "internal/battencli/predrive_test.go, TestFreshStartCommitsWorktreeCreateThroughTheSeam: how is the ClaimStart seam filled, does it meet PATTERN-test-stand-ins, and would the test fail if the claim were removed from seedAbsentStatus?"
  - "internal/battencli/seedstatus.go, seedFreshStatus: when the board claim succeeds and the status file write then fails, what state is left, does the error name a way forward that works, and do the comments describe it?"
  - "internal/boardengine/ownerplan.go, claimBoardEntry: the claim is written after a board pull. What happens when another machine has pushed a draft over the entry, and does the diff, the decision record or a ruling say that this is accepted?"
---

The entries cover the three gating areas and the two lower-severity paths around the start claim.
