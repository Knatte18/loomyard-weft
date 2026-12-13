---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The check sits before the fz.join.joined branch, not after it: that branch leads a batch that lands the run's own entry at the head the merge under the lock left. A halted run also gets the failed queue outcome, so no other leader takes that head."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

An earlier fixer session committed the fixes.
This session checked each against its finding, kept them all, and added one test comment.

- F1: a path ending at a file pattern's directory (`.vscode`, `web/.vscode`) counts as an autorun file.
  Added to it: the approval of a change listing a path that is no regular file holds only at the approved head.
  Without that, approving a `.vscode` symlink would survive a later edit of the link's target, which no path comparison sees.
- F2: `landUnderLock` runs `autorunStop` after the merge and gate under the lock, and keeps a halted run out of batches.
  The row's resolver wraps `recordingResolver`, which cannot move the task head by itself.
- F3: `autorun-approve` refuses a worktree with uncommitted paths, read with `verifytree.DirtyPaths`.
- F4: an approval holds only when its `Paths` list every touched file.
- F5: `autorun-approve` refuses a call that carries a strand name.
- F6: the halt reason names the approved head and the comparison error.
- F7: the `lymdirs` package doc names `AutorunApprovalDirName`.
- From the earlier session's self-check: `parentHoldsWork` and `ownerHoldsReadReason` moved to `finalize_owner.go`,
  and the `finalize.go` length entry is lowered to 1615.
  The `landingshed` package doc and the verb's success note state the link exception.
- From this session's self-check: the `TestFinalize_AutorunFiles` comment states the link exception.

The tier 0 run over `cmd/lym`, `autorunfiles`, `landingshed`, `loomcli` and `lymdirs` passed.
After the comment change, the tier 0 run over `cmd/lym`, `landingshed` and `loomcli` passed,
and so did the tier 1 run over `landingshed` and `loomcli`.

Red-checked by the earlier session, each failing with its code broken (this session changed no assertion):

- `TestTouched/DirectoryOfAFilePattern`: returned no paths.
- `TestFinalize_AutorunFiles/AutorunFileMergedUnderTheLockHalts`: landed with the check removed;
  with only the batch exclusion removed, the queue entry held no outcome.
- `TestFinalize_AutorunFiles/ApprovalNotListingAFileHalts` and `ApprovalOfADirectoryPathHaltsAtALaterHead`: landed.
- `TestFinalize_AutorunFiles/ApprovalThatCannotBeComparedHaltsSayingSo`: the reason lacked the clause.
- `TestAutorunApproveVerb/RefusedInAnAgentSession` and `RefusedWithUncommittedPaths`: recorded an approval.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the test comment lacks the link exception: fixed.
- fix-proposal: no findings.

Carried from the earlier session's self-check:

- fix-code-correctness, BLOCKING, `finalize.go` over its file-length entry: fixed.
- fix-code-consistency, MEDIUM, `landingshed` package doc lacks the link exception: fixed.
- fix-code-consistency, LOW, the success note lacks the link exception: fixed.
- fix-proposal, MEDIUM, a gitlink hidden by `ignore = all`: disputed.
- fix-proposal, MEDIUM, index flags hide an edit from the dirty check: deferred.

## Disputed

- fix-proposal gitlink finding (earlier self-check), ground `premise false`:
  `internal/gitrepo/treereads.go:168` already passes `--ignore-submodules=none` to the diff behind `ChangedPaths`.

## Deferred

- Index flags (earlier self-check, fix-proposal).
  A file marked `assume-unchanged` or `skip-worktree` can differ from HEAD while `git status` reports nothing,
  so `autorun-approve` can approve content the operator did not review.
  A marked and deleted file is also dropped from the list by the working-copy presence read in `AutorunFilesChanged`,
  in the verb and in Finalize alike.
  Closing it needs the parent's decision on whether the halt defends against an agent that manipulates the index.
  If it does, presence and content must be read from the commit, or a flagged autorun path refused, in both callers.
- Not raised by any finding: a link to a directory that the parent branch already holds hides edits of its target,
  since no changed path names the link.
  Closing it needs a read of the head tree's links, which the same decision would cover.

## Rulings

None.
