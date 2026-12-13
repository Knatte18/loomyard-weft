```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1/F2 fix (kept git failure in `Delta` and `EncloseAt`, `CheckFloor` unexported, new test).

I found one low-severity bound and no wrong result, broken caller or vacuous test.

**LOW: `quarryGit`'s "not git's own rejection" test is `*gitexec.GitError`, which also covers a git that did not reject the call.**
- **Changed text:** `internal/planglyph/repo.go`, `quarryGit.run` and its `failure` field comment; the new `Delta` doc sentence ("A git call can fail other than by git rejecting it…") and the matching `EncloseAt` sentence.
- **What happens:** a `git show` killed by a signal outside the freeze verb (an OOM kill, say) gives an `*exec.ExitError` with `ExitCode()` -1. `runAttempt` returns that as `exitCode=-1` with a nil error (`internal/gitexec/gitexec.go`, the `exitErr.ExitCode()` branch), and `Run` wraps it in a `*GitError`.
- **Result:** `run` does not keep it, quarry turns the read into a `DeltaEntry.Refusal`, and `Delta` succeeds without that file's changes, although git rejected nothing.
- **Weight:** quarry's earlier `ExecGit` behaved the same way, so the fix did not introduce it, and the review's own proposal set `*GitError` as the line. What remains is that the comments read slightly broader than the code.

**Checked and holding:**
- **Floor error without `CheckFloor`:** the first `rev-parse` returns a `*FloorError`, which `run` keeps. `Delta` returns it with `%w`, and `index.Delta` (`index.go:135-140`) passes it on bare, so `postbatch` still stops the batch.
- **Refused or unstartable git mid-query:** it is checked before quarry's `err`, on both the success and failure paths of `Delta` and `EncloseAt`.
- **Other `openRepo` callers:** they discard the runner and run no git. `openRepo`'s signature is unchanged.
- **`CheckFloor` callers:** the earlier grep showed only `runCoreWithin`, `Delta` and the tests, and all are updated.
- **New test:** the `Delta` row failed with `<nil>` when the line that keeps the error was removed. The `EncloseAt` row failed with `ErrQuarryUnavailable`. Both ran red against the defect.

Tool calls (1), no throwaway repository created:
- A grep for unqualified `Delta`/`EncloseAt` callers, the `index.Delta` body and the error constructors in `confine.go` and `repoconfig.go`. My context held neither `index.go` nor those two files.
