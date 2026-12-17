```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed (the `checkHostGit` guard and wrapper, and the doc comments).

The code holds:
- **No git checkout:** `dotgit.Read` returns `ErrNotRepository`, so the start is allowed, matching the `tentGuards` loop.
- **Linked worktree:** the read succeeds and the policy is checked as before.
- **Other read errors:** they fall through to `CheckHostGit`, which reports them.
- **Callers:** both still hold.
- **Existing refusal rows:** they build a linked worktree, so they still fail if the check is removed.
- **Tests:** the fix added none.

**MEDIUM**
- **Changed behaviour:** the new `ErrNotRepository` early return in `checkHostGit` (`internal/shuttleengine/tenterreach.go`).
- **Summary:** several statements still say every tented start in a hub is refused while the policy is missing or not approved. A worktree root with no git checkout is now started.
- **Evidence:**
  - `pattern/PATTERN-tent-git-writes.md:132`: "A tented launch or revival in a hub is refused while the hub's host git policy is missing or not approved".
  - `internal/shuttleengine/doc.go:79` says the same for a launch, revival or restart, and `docs/overview.md:859-860` for a launch or revival.
  - The doc comments this round added to `RevivalWrap` and `launchWithTenter` in `tenter.go` state the refusal without the exception, as does the one on `checkTenterStart`.
- **Where the exception is recorded:** only the `checkHostGit` doc comment and `_lym/landing/summary.md` name it. Adding it at least to the PATTERN rule and the package doc would close this.

Tool calls: none.
