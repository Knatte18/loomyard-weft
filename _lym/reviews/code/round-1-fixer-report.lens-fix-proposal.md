```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the F1 and F2 proposals the fixer carried out.

**MEDIUM**: a git ended by a signal still counts as git rejecting the call, so F1's silent loss survives for it.

- **Changed text:**
  - `internal/planglyph/repo.go`, `quarryGit.run` (`!errors.As(err, &rejected)`) and the `failure` field comment ("not git's own rejection of it").
  - `Delta`'s and `EncloseAt`'s doc comments ("other than by git rejecting it").
- **Case:** the `git show <from>:sub/a.ts` child is killed, for example by the OOM killer under a memory cap.
  - `runAttempt` takes `exitErr.ExitCode()`, which is -1, with a nil `err` (`internal/gitexec/gitexec.go`, the `*exec.ExitError` branch).
  - `runWithStdinAndEnv` turns that into a `*GitError`, so `run` does not keep it.
  - quarry's `deltaEntryForChange` turns it into a `Refusal`, and `Delta` returns success without that file.
  - Under the freeze verb the same kill arrives as 128 plus the signal number (`runAttempt`'s doc comment), also as a `*GitError`.
- **Why it matters:** git rejected nothing, yet the new comments say such a failure is returned as itself. The proposal's `*GitError` test is too coarse for the harm the finding names. quarry's `ExecGit` dropped this case too, so the fix did not make it worse.
- **Possible change:** also keep a `*GitError` whose `ExitCode` is below 0 or above 128. git's own fatal exit is 128, so bad revisions still read as `ErrQuarryUnavailable`.

I found no breaking case for F2: unexporting `CheckFloor` leaves no caller or doc reference behind in what the fixer's `*.go`/`*.md` grep showed, and the gate with guards passed.

Tool calls: none. I created no throwaway repositories.
