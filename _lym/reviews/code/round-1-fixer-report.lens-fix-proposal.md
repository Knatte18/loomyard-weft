```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged each proposal the fixer carried out or adapted (F1, F2, F4, F6, F7) and found one issue.

**MEDIUM — F6, the kept-ask wording states a bound the code does not hold**
- Changed text: `internal/driftengine/judgesnapshot.go` `keptAsksDir` doc, "reads them back to seed the live ask record and reports when those are missing". `internal/driftengine/doc.go` carries the same bound as "to seed the live ask record and reports when those are missing".
- Problem: the "when those are missing" condition is true for the record but false for the reports.
- Evidence: `internal/burlerengine/parentreview.go:284-303`. `restoreParentReports` reads the kept report copy and rewrites the live report with `fsx.AtomicWriteBytes` whenever the copy exists. It does not check whether the live report is missing, so an edit to a kept report copy overwrites a live report that was present. Only `seedParentAsks` (`parentreview.go:306-324`) is conditional, and it runs when the live record is missing.
- Consequence: the stated bound understates what an edit of the copies can reach.
- Suggested wording: the copies are read back into the live record when it is missing, and into the live reports whenever the machinery restores reports. I did not read where `restoreParentReports` is called from, so this wording is unverified.
- Severity: the rubric's MEDIUM (a stated bound the code does not hold), though the comment only understates the risk.

**No findings from the other proposals.**
- F4 (`frontDecision`, `treeIdentity`, `registerRunner`): `callKeyDir` still keys on the hub anchor plus `call.dir`, which is the plain worktree's own directory, so runs keep one key per plain worktree. `treeIdentity` now reads the plain root, so the join check still compares the plain worktree's tree, not the hub worktree's.
- F2 (`ownWrites`): this is the fixer's own change. A file the walk removed is recorded as nil and is restored only while it is still absent. A local file an operator re-creates meanwhile is kept.
- F1 (the written-overrides record): this is the fixer's own change. `ClearRunMarkers` (`internal/battenshed/rownotice.go:29-58`) removes only files with its two listed suffixes. The new `-local-overrides.json` record survives a fresh batten run, so stale removal keeps working across runs.
- F7: the validator accepted `hub`.

Throwaway repositories created: none.

Tool calls (2 of 6):
1. Bash: grep of `restoreParentReports` and `seedParentAsks` in `internal/burlerengine/parentreview.go`, to check the F6 "only mirror" and "when missing" claims. My context had no source for the ask machinery.
2. Bash: sed of `internal/battenshed/rownotice.go` lines 25-70, to check whether `ClearRunMarkers` would delete the new record file. My context had no source for it.

(A first grep for `ReadDir`/`RemoveAll` on scratch dirs gave the list of callers that led to call 2.)
