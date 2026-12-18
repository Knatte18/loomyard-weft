```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I stepped through each function and branch the diff adds or changes.

**Cases run**

- `gitexec.(*Runner).startOnce`, `internal/gitexec/runner.go:189`. It now calls `startShell` once.
  - Start succeeds: returns nil to `start`, which returns nil. Correct.
  - Start fails with a `FreezeRefusedError`: `start` wraps it and does not mark the runner broken. Correct.
  - Start fails with a spawn-again error: the retry loop in `start` still covers it. Correct.
  - tenter refuses with a missing-layer line and the file at `program` was replaced meanwhile: there is no second start now, and the refusal passes up unchanged. This is correct as long as no tenter build in use still has the old probe. The tenter command runs inside the lym binary (`cmd/lym/main.go:25,111-127`), so the bump covers every build from here on.
  - Transitional window: a caller built from this diff could only exec a pre-fix file on disk after a rollback. A pre-fix caller still has its own retry. No regression.
- `tenting.Confinement.runCheck`, `internal/tenting/tenting.go:801-832`. It is now one start with unnamed returns.
  - Exit 0: returns `checkOf(0, stderr)` and stdout. Correct.
  - Exit greater than 0: returns `checkOf(code, stderr+stdout)` and an empty string. Correct.
  - Deadline exceeded: the error matches `ErrCheckTimedOut`. Correct.
  - tenter fails to start (error but no exit code): the error is wrapped and does not match `ErrRefused`. Correct.
  - Every branch returns all three values explicitly. The old version shared named returns through a closure; nothing like that is left to shadow or swallow an error. Correct.
- `tenting.MissingLayer`, `internal/tenting/missinglayer.go`. Only the import changed.
  - Empty output returns "". Correct.
  - tenter's line for the namespaces layer returns "namespaces". Correct.
- `tenting.HostGitStartRefusal`, `internal/tenting/hostgit.go:157`, which the new test drives.
  - Missing-layer cause: returns the installed-and-approved message wrapping the cause. It does not match `ErrHostGitNotApproved`. Correct.
  - Not-approved cause: wraps `HostGitRefusal` and the cause, and matches both. Correct.
- `TestHostGitStartRefusal`, `internal/tenting/hostgit_test.go:151-189`.
  - I ran both rows against the code above. The expected values are literals, `errors.Is` on the cause holds through `%w`, and the boolean comparison is right. Correct.
- Subtest `AnUnlinkedOrReplacedBinaryStartsWithEveryLayer`, `internal/fabricengine/broadhostgit_linux_test.go:193-252`.
  - Unlinked binary: the script links the kept file, opens it on fd 9, unlinks it and execs `/proc/self/fd/9`. Under v0.11.0 the probe mounts `/dev` and `/dev/null` instead of the running binary's own path. `run()` should return nil, and the test asserts nil. Correct.
  - Binary replaced during the start: the same, plus `mv -f` of a new link over `tenter`. The test asserts nil. Correct.
  - Cleanup: `RemoveAll(tenter)` and then the rename restore the original binary. Correct.
  - Skip: the subtest skips when namespaces is not enforced. Correct.

**Findings:** none.

**Tool calls**
1. `sed -n 790,850p internal/tenting/tenting.go`: the full body of `runCheck` after the change. The diff showed only its opening lines.
2. A grep for how the tenter binary is built and versioned: to see whether the bump reaches the tenter binary that actually runs. The manifest did not cover it.
3. A grep of `cmd/lym/main.go` and the tenter call sites: it confirmed that tenter's command runs inside the lym binary.

I created no throwaway repositories.
