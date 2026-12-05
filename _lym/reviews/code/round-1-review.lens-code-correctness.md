```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the `StartRootFarm` no_new_privs skip and its new test.

**Each function or branch, the case I ran, correct or not**

- `StartRootFarm`, prctl read returns 0 (a local run on Neve, where no thread has no_new_privs). The code goes on to `subordinateRanges` and runs as it did before the diff. Correct.
- `StartRootFarm`, prctl read returns 1 (inside a farm run). `installRunFilter` (`internal/farmserve/sandbox_filter_linux.go:42-48`) sets no_new_privs and then installs the filter with `SECCOMP_FILTER_FLAG_TSYNC`. The kernel's thread sync also copies no_new_privs to every thread, and every process forked afterwards inherits it. So whichever thread the unlocked goroutine is on reads 1, and `Skipf` fires before any spawn. Correct.
- `StartRootFarm`, prctl read fails. `runFilter` (`sandbox_filter_linux.go:60-100`) passes `prctl` through to `allow`; only vsock `socket`, `io_uring_setup`, foreign-ABI calls and some core-limit calls are refused. `PR_GET_NO_NEW_PRIVS` fails only on a kernel older than 3.5. So `Fatalf` is reachable only on an unsupported host, and the error it reports is not swallowed or misnamed. Correct.
- `StartRootFarm`, the goroutine moves to another thread between the prctl read and the `newuidmap` spawn. The answer would differ only if the process's threads disagree on no_new_privs. That happens only in the new test, where the goroutine is locked to its thread, and the read and the spawn happen on that same thread. Correct.
- `StartRootFarm`, no_new_privs set on a host that also lacks `newuidmap` or a subordinate range. The no_new_privs skip runs first and names its own cause. Both reasons end in a skip, so the result is the same either way. Correct.
- New test, `PR_SET_NO_NEW_PRIVS` succeeds. The subtest's thread is locked, and `StartRootFarm` reads 1 on that thread and calls `Skipf`, which ends the goroutine. Its thread is still locked, so the Go runtime ends the thread with it, and no other test runs on a thread carrying the flag. While a thread is locked, the runtime starts new threads from its template thread, so the flag cannot reach a new thread through a clone. `started.Skipped()` is read only after `t.Run` returns, which waits for the non-parallel subtest, so there is no race. Correct.
- New test, `PR_SET_NO_NEW_PRIVS` fails. `Fatalf` fails the subtest, and the parent then adds a second error because the subtest did not skip. Both reports are accurate, and nothing is left inconsistent. Correct.
- New test, run inside a farm run where no_new_privs is already set. Setting it again succeeds, and the test skips and passes. Correct.

**Findings:** none.

**Tool calls:** none. My context already held the target, `installRunFilter` and `runFilter`.

**Throwaway repositories created:** none.
