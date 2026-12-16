---
round: 1
focus:
  - "Origin-only delete across the hand-over to the teardown child (`teardownchild.go` `originOnlyMoved`, `teardownjob.go`, `cleanup.go` `readUnderLock`): between the listing and the child's tag and delete, can a pair add or a run claim make the branch live again (a new local branch, origin's tip unchanged, a new ledger entry), and does anything still stop the delete then?"
  - "Which origin-only branches count as needed by a run (`cleanuporiginonly.go`, `OriginOnlyBranches`, `LedgerRun.Running`): compare with the goal's 'no live pair and no run another machine owns', check slug derivation under a branch prefix, what the owner reader and the ledger at origin's board tip see for queued, halted, done or reused slugs, and whether every unreadable input keeps the branch and is named."
  - "Merged pull request counted as landed (`mergedpr.go`, `readUnlanded`, `remoteWarpKeptReason`, `describeRemoteCandidate`, `checkUnlandedRemoteTip`): can any path delete a tip that is not the merged head, or keep one that is? Check the dry run against apply, the second read with local branches left out, a failed lookup's reason, and the single-page listing."
  - "Envelope and reporting for origin-only entries (`fabriccli/cleanup.go`, `describeOrphan`, `CleanupSkippedReasons`, `OriginOnlySkippedReason`): under `--apply --remote`, do `remote_pending`, `archive_tag`, the failed/attempted counts and the skipped reasons say what really happened, also when the child keeps a moved branch or the records store has no origin?"
  - "Tests for the new behaviour: does something exercise the engine's read of origin's ledger and owners (including the fail-closed cases) and the merged-head pass in the real gate, and do the changed integration tests still check what their names say?"
  - "Text against code: the help strings and `doc.go`, the comments on `Cleanup` and `CleanupRemoteWarp`, and the `PATTERN-fabric-boundary.md` entry, each against what the diff actually does."
---

The decision record holds the goal only; its other sections are empty and there is no plan, so scope is measured against the two issues in the goal.
Both changes widen what `--apply --remote` deletes on origin, which is why the first three entries look at the paths to a delete.
