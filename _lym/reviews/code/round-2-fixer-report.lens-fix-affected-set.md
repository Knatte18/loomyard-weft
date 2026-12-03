```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix for F1, F2 and F3.

Findings left unchecked: none. F1 and F3 were each rerun as a search; F2's set of six calls is already shown in context.

1. **LOW**: F3's rewording missed two sibling comments, in `internal/fabriclayout/origintypes.go:354` and `internal/fabriccore/teardownjob.go:55`.
   - The fix replaced "a branch made for another slug" with "a pair a checkout left on another branch" in `remove.go`, `removal.go`, `verbresults.go`, `fabric.go`, `fabriccli/doc.go` and `docs/overview.md`.
   - These two still state the old condition: "It is set only when the removed pair stood on a branch made for another slug and that tip differs from WeftTip." and "A removal of a pair standing on a branch made for another slug sets it to the job of the slug's own branches."
   - Both are now wrong for `knut/<slug>` checked out beside the pair's own `<prefix><slug>`. That branch names the same slug, yet `inspectPair` takes the own-branch path, so `Then` and its tip are set.

No other gaps:
- **F1:** the `ResetToOrigin` seam in `parentseams.go` is the only production caller of `ResetParentToOrigin`, and it now goes through `resetUnderParentLock`.
- **F2:** all six calls have a row with a process count and a load figure.
- **F3:** the other `slugOfBranch` sites (`cleanup.go:103`, `cleanupremotewarp.go:113`) name a branch's slug for cleanup and do not decide a removal's own branch.

Tool calls (3 of 6; none created a throwaway repository):
- Grep for other-slug and another's-branch wording across `internal`, `docs`, `cmd` and the change description: my context held only the files the fixer had opened.
- Grep for `slugOfBranch`, `SlugOfBranch` and `OwnBranch` decision sites: the earlier search covered only `fabricengine` and `fabriccore`, before the edits.
- Grep for parent reset callers and "takes no lock" or reset way-forward claims: my context held no repo-wide search after the edits.
