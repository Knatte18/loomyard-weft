```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals of F1 to F6 that were fixed as proposed.

Findings:

- LOW — F1, `internal/gaterun/prebuild.go`, the second `build.sourceKey(ctx, spawnTier) != sourceKey` check before `indexSource`.
  - **Case:** a compiled file is edited while `go build` reads it, then reverted before the second key is hashed. The two keys match, but the binary holds the edited content and is indexed under the unedited source's key. The proposal narrows the window and does not close it.
  - **Evidence:** `prebuild.go`, where the key is hashed from file content before and after the build and nothing ties the binary to either hash.
  - **Why LOW:** the edit-and-revert case is narrow, and the new doc line says the build is not indexed only when "its source changed while it ran", which matches the check. No change is needed.

No findings for F2, F3, F4, F5 and F6:

- **F2:** a grep showed `Attempt.Stamp` has no other user. `BuildStamp` is still used in `gatecli/starttree.go`, and the farm's `StampFlags` line is kept.
- **F3:** the narrowed wording matches the farm path the review cited.
- **F4:** `lymSourceKey` returns before `go list` runs in the stand-in, so dropping only `env` records still leaves the two-record assertion satisfiable. The fixer's tier1 run passed.
- **F5:** the readers of `treeFile` tolerate an absent file.
  - `detachrun.go:402` falls back to reading the worktree itself.
  - `detachfront.go:717` leaves `js.recorded` zero, so a front does not join the re-run and starts its own. Before the change, a stale identity would also have failed the join comparison. This is not a regression.
- **F6:** the docs are accurate.

No throwaway repositories created.

Tool calls:
1. `grep -rn treeFile internal/gatecli`: to find every reader and writer of the tree file; my context only showed `detachrun.go`.
2. `Read internal/gatecli/detachfront.go` lines 705-739: to see how a front treats an absent `tree.json`; my context lacked that file.
