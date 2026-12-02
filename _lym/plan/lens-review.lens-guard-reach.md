```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan: for each guard, refusal, branch and test row the cards add, whether it can be reached.

**BLOCKING — Card 7, D5 row "in the commit Finalize's records push carries".**
- The index row written before `LandLocally` does not ride the records commit that the landing holds back.
- `writeIndexRow` runs in `pushParent` before `LandLocally`. With pushes on, that path's commit is `recordHeldLanding` → `commitRunStatus`, which stages only `shedrun.StatusRel(l, shedrun.SelfRunID)` (`internal/loomcli/landingdeps.go:1069-1071`, `CommitAnchoredPaths(..., []string{shedrun.StatusRel(...)}, ...)`).
- It never goes through `statusCommitPathspec`, so card 1's kept-directory entry does not reach this commit.
- The card's claim that "Finalize's own status commit, which card 1 makes stage the kept directory, carries the row" holds only on the `PushSkipped` / nil-`LandLocally` branch, through `pushRecords` → `CommitStatus`.
- So card 7's tier-1 row "the row is in the records commit" fails on the normal path. `commitRunStatus` or `recordHeldLanding` needs to stage `shedrun.KeptDirRel()` too, and no card lists them.

**BLOCKING — Card 7, `keepTaskTip` exception 2 fires on a merge record that Parent-Align wrote.**
- Parent-Align and Finalize share one merge record:
  - `readMergeBefore` reads `deps.MergeRecordPath` (`internal/landingshed/parentalign.go:46`).
  - Parent-Align writes it (`parentalign.go:498`, `parentmerge.go:90`).
  - Finalize writes the same path (`finalize.go:1653`).
- At Finalize's first merge-in, the task tip is still the `MergeCommit` (or the up-to-date `TaskHead`) that Parent-Align's last merge-in left, because no code commit comes between them. So the exception "task's tip is still the commit the last merge-in left" skips the write, and the landing record holds no `KeptTip`.
- `settleLanding` then falls back to the task head. After a `--ff` merge-in onto a hand-merged parent with another run's commit on top, the task head is that other run's commit. `FindLanding`'s ancestry-first search then names the wrong commit.
- This breaks D5's hand-merge criterion. The guard needs to apply only when `keptTip` is already set, or only to a merge record Finalize itself wrote.

**MEDIUM — Card 7, `TestFinalize_IndexRowOverRealParents` row "hand squash, then a failing gate that halts, then a resume".**
- This order cannot occur. After a hand squash, `parentHoldsWork` is true (`HoldsWork` holds after a squash, `parenttips.go:208-211`).
- `mergeUnlocked` then returns nil without merging (`finalize.go:450-452`).
- Under the lock, `actOnOutcome` answers `queueHeld` (`finalize_queue.go:108-109`), and `newQueueHub` wires a `Queue`. So `landHeld` runs, with no merge-in and no gate (`finalize_queue.go:134-153`), and `recordingGate` never fails.
- The reachable order for the added entry's criterion is: merge-in, then gate halt, then the operator's hand squash, then a resume through `landHeld`.

**MEDIUM — Card 9, rule 2's current-directory refusal cannot be reached.**
- The card checks "exists and is not empty" before "equal to cwd or holding it".
- `resolvePrime` admits only the prime worktree (`internal/reportcli/cli.go:61-78`), which is never empty. So `--extract .` and any ancestor of cwd are always refused as non-empty.
- `TestLandedVerb`'s row expecting the current-directory refusal and its way forward therefore gets the wrong refusal. The cwd check must come first.

**MEDIUM — Card 9, `TestLandedVerb` row "a failure part-way: a file under dir's sibling path made unwritable through `permkit.Chmod`".**
- That setup cannot exist. Rule 4 makes the sibling with `os.Mkdir` and refuses one that already stands. So no file can be placed under the sibling before the run, and making the sibling's parent unwritable fails `os.Mkdir` before any write.
- As described, the row never reaches the "failure after a partial write removes the sibling" branch. It needs a seam, such as a write hook or a tree-reader stand-in that fails on a later entry.

**LOW — Card 4, the copy in `fixerSession.judge` runs before the dirty-tree branch.**
- A turn that leaves a dirty tree without rewriting the report makes the copy duplicate the previous turn's report under a new sequence number (`fixerrun.go:322-336` re-prompts without a report check).
- So one kept "turn" copy can be a stale report.

Tool calls beyond what my context held:
1. Grep of `WriteMergeRecord`, `readMergeBefore` and `MergeRecordPath` across landingshed, with `readMergeBefore`'s body: to confirm Parent-Align and Finalize share one merge record, which `keepTaskTip`'s exception reads.
