```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** correctness check of the code this round's fix changed.

One finding.

**LOW** — `internal/fabricengine/hostgit.go`: the new `asRefusal` case for `tenting.ErrCheckTimedOut` can say "with nothing changed" after the step has already changed things.
- The case returns `startTimedOutRefusal`, whose text is "check the host git start, with nothing changed: …".
- The fix lets the shell start again mid-step, through `endUnfrozenShell` or after `Suspend` in `lockHostRecords`.
- Concrete run: a reset-kind `HostGit` starts its shell at open, outside the freeze verb. `ResetMoving` then pushes and runs `moveOwnRef`. A `git_check` start registers, so the `Run` inside `resetIndexAndWorktree` ends the shell and starts a new one. That start exceeds `startLimit`.
- `unfinishedReset(…, h.asRefusal(err))` then reports that origin and the local branch are at the target, with a cause that reads "with nothing changed".
- On the records-lock path, `refuseGitlinks` and other confined runs after `Suspend` pass through the same case once the step has written files.

Otherwise I traced the changed branches and their callers and found nothing wrong: the bounded start, `runnerStartError`, the refreeze, `Suspend`, the `cwd` stat, the lease reorder in `reset.go`, the `RunWrapped`/`NewConfined` removal and the `wrap` parameter removal. I ran no tests and relied on the parent's red checks for the new assertions. Nothing tests the `Suspend` in `lockHostRecords` or the lease order in `reset.go`.

Outside this lens: `recordHostCorrespondence` still waits on a blocking lock (`AcquireWriteLockNoFollow`) while the runner can hold the session frozen. A tented commit appears to take the same lock, so it looks like the same hang class as F4, on a short-held lock. The fix did not touch it.

I made no further tool calls and created no throwaway repositories.
