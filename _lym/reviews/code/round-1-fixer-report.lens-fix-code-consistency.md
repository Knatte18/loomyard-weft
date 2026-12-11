Checking the fix set for consistency with its surroundings, I found two stale points and one finding I left unchecked.

**Findings**

- **LOW** — `internal/lymtemp/run.go:41`, the `newRun` doc: "newRun sweeps the root of dead owners' run directories, then creates a run directory". F7's set is the descriptions that say the sweep takes only run directories. The fix covered `runPrefix`, `cleanupcli/doc.go` and `docs/overview.md`, but `newRun` calls `r.Sweep(true)`, which now also removes session directories and orphan owner files. The line stayed as it was. A rerun of the search shows this as the only member of the set left out.
- **LOW** — `internal/tenting/tenting.go:382-384`, the `ForAgent` doc. It says the session directory is one per `sessionOwner`, an absolute path "whose life bounds the directory's". It does not say that `lymtemp.SessionDir` now refuses an owner that does not exist, or one whose owner file names another owner. The "It fails when…" list is the caller-facing contract for `sessionOwner`, and it doesn't carry either new refusal. Nothing else on `ForAgent`'s doc contradicts the change.
- **Unchecked, F1's owner set:** I read the `SessionDir` callers' owners and found they exist at call time. The sources are `lymtemp.Dir()` in `CodeRunConfinement` and `claudecli/machine.go:351`, the run directory or `findOpenSession`'s directory in `strandSessionOwner` (falling back to `worktreeRoot`), and the opened session's directory, now created by `MkdirAll`. I did not check that the test owners (`root` and `worktree` in `tenter_test.go`, `tenterreach_test.go` and `tenting_test.go`) are `t.TempDir()` paths. I read only their call sites. The gate run passed, which supports it.

**Consistent**

- F2's set, the "never touches a file" claims, now agrees across `PATTERN-lym-files.md`, `lymtemp/doc.go` and the other places the repo-wide search turned up.
- `cleanupcli/doc.go`, `docs/overview.md` and `lymtemp/doc.go:29` agree on what the sweep removes.

**Tool calls**

1. A repo-wide grep for the sweep-description phrases, to rerun F2's and F7's searches across the repo. My context held only the files the fixer read.
2. A grep for `Root.Sweep`, `.owner` and "session director" outside the changed `lymtemp` files, to look for other callers and docs. My context lacked them.
3. Reads of `tenter.go`, `machine.go` and the `AgentConfinement` doc, to check the owners that callers pass.
4. Reads of the `ForAgent` doc and a grep of `lymtemp.go` and `root.go` for "sweep", to find other docs on the contract. My context lacked those files.

No throwaway repositories were created.
