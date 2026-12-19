---
round: 2
focus:
  - "`runParentTips`'s `readAncestry` in `internal/fabricengine/parenttips.go`, with `ParentTipsRule` and `ParentTipsVerdict` in `internal/fabriccore/parenttips.go` and `IsAncestor` in `internal/gitrepo/ancestry.go`: does each ancestry check run only when its answer is read, and do the facts and errors match the replaced `AheadBehind` read for equal, behind, ahead, diverged, unrelated and shallow histories?"
  - "`_lym/landing/summary.md` (`## To check` and `## Design decisions`) against the board entry's `## Done when`, which asks the tier1 git census of `internal/loomcli` to fall by at least 1,000 from 5,058: is the bar met or settled by a ruling in the record's `## Rulings`, and does the description state the measured figures and the process costs accurately?"
  - "`MergeTree` in `internal/gitrepo/merge.go`, whose kept answers serve every caller in the process, including `parentMergeRejection` in `internal/websterengine/gitwrap.go` and `mergeChangesNothing` in `internal/fabricengine/dirtiness.go`: does the code or the change description match the goal's once-per-Finalize scope?"
  - "`withSharedReads` in `internal/landingshed/finalize_reads.go` and the `MergeBase` calls of `strayLymStop` (`internal/landingshed/straylymdirs.go`), `autorunStop` (`internal/landingshed/autorun.go`) and `readMergeBefore` (`internal/landingshed/parentmerge.go`): is the merge base shared per Finalize, or does the change description say correctly why not?"
  - "The package doc in `internal/gitrepo/doc.go` on changed paths, against the cases `changedPathsInProcess` hands to git: is the list complete?"
---
