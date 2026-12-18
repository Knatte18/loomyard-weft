```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix's code changes.

No findings.

- **`releaseLoopLockAfterProbeGrace` guard:** at today's `ProbeGrace` of 250 ms, `want` is 600 ms and the 600 ms hold passes. At a 500 ms hold, or a 400 ms grace, it fails. Both callers run it on their subtest goroutine, so `t.Fatalf` is valid there, and the parent's red check saw both subtests fail.
- **`moveaccount_integration_test.go`:** each OS branch builds exactly one command, with the same program and arguments as before, and neither is `git`.
- **The `os/exec` exception in the comments:** `internal/proc`'s external `proc_test` files use no `exec.Command`, so limiting the exception to in-package tests holds.
- **`tierpurity_test.go`:** the change is to a header comment only and agrees with `bannedTokens`.

Extra calls:
- `grep` of `^package` and `exec.Command` over `internal/proc/*_test.go`: my context did not show which of those files are in-package.
