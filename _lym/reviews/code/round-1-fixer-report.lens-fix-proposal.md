```yaml
lens: fix-proposal
outcome: reported
```

Task: challenging the reviewer proposals the fix carried out as proposed (F2, F3).

1. **LOW**, `pattern/PATTERN-tent-git-writes.md`, "The start check", the added sentence "An approved policy whose approval had a layer the machine lacks now refuses it too, …".
   - **Problem:** the proposal covers only the tented case. The next line, "A launch or revival at shim in a hub is refused for a missing or unapproved host git policy too", is now incomplete, because a shim start gets the missing-layer refusal as well.
   - **Evidence:** `internal/shuttleengine/tenterreach.go`, `checkHostGit`, is documented for "A session inside tenter or at shim" and returns whatever `fabricengine.CheckHostGit` refuses. That includes the missing-layer text from `HostGitStartRefusal` in `internal/tenting/hostgit.go`.
   - **Also unclear:** "refuses it too" follows a sentence ending "lym installs and approves no policy itself", so what "it" refers to is hard to tell.
   - **Possible wording:** put the sentence after the shim line, as "Both starts are also refused under an approved policy whose approval had a layer the machine lacks now, …".

2. **LOW**, F2's removal of "once" (`Check`, `CheckLine`, `CheckSockets`, `runCheck`).
   - **Problem:** the proposal's set left out one doc with the same claim. `internal/hubgeom/doc.go:15` still says "that reader starts tenter once for a check each time it is called".
   - **Evidence:** the reader is `CodeRunConfiner` (`internal/hubgeom/coderun.go`), which calls `shuttleengine.CodeRunConfinement`. Its check goes through `Check` and `runCheck`, which now starts tenter again after a replaced binary.
   - **Unverified:** I did not read the body of `CodeRunConfinement`. The link to `Check` rests on the `seams.check` use at `internal/shuttleengine/tenter.go:197`.

The dropped "once" in the four edited doc comments is otherwise correct.

I created no throwaway repository.

Tool calls (3 of 6):
- grep for `CheckHostGit`, `runCheck` callers and "tenter once" wording: my context did not show who else calls them or repeats the claim.
- read `tenterreach.go`, `hubgeom/doc.go` and `tenting/hostgit.go` spans, plus a grep in the same call: my context lacked the shim path, the doc sentence and the refusal text.
- grep for `CodeRunConfiner` and the check call sites, then a read of `hubgeom/coderun.go` (two calls): my context lacked what that reader starts.
