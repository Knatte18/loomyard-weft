```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD (fix-claims lens).

**Findings**

1. **MEDIUM.** D12: "the guard facts the caller's counter needs (each guard kill with its slice-pressure flag, the process-cap line and the memory-cap line)" and "The caller's counter … builds … the inputs of `runnerCrash` and `stoppedOnSlicePressure`".
   - The result message as listed carries no timed-out fact, so the caller cannot build those inputs.
   - Both functions read `result.record.TimedOut` (`internal/gatecli/tierrun.go:474`, `:482`).
   - Locally, `timedOut` comes from the caller's own `tierCtx` deadline (`tierrun.go:172`). In D12 the runner applies the timeout ("plus a grace"), so the caller has no source for `TimedOut`, or its own deadline fires before the runner's grace ends.
   - The message needs a timed-out flag, or D12 must say that the caller's clock decides `TimedOut`.

2. **LOW.** D8: "`apt-get -o DPkg::Lock::Timeout=300 update` … so a held dpkg lock is waited on for at most 300 s".
   - This is unverified for `update`, which takes the apt lists lock rather than the dpkg frontend lock.
   - Neve's apt 3.2.1 knows the `DPkg::Lock::Timeout` option, but I could not find out whether `update` applies it to the lists lock. The 300 s bound may not hold for the first command.

3. **LOW.** D2 Evidence: "`sha256sum` ships in Ubuntu's coreutils package, marked `Priority: required`".
   - The same paragraph's own output shows that on Neve `sha256sum` comes from `coreutils-from-uutils`, not from the `coreutils` package whose priority was printed. The evidence shows the priority of one package and the file of another.
   - Septim's 24.04 shipping it in GNU `coreutils` is inferred, not shown. The sentence should say so.

4. **LOW.** Constraints, non-root mode: "`unshare -Urn` with loopback up works unprivileged on Neve" is cited as the mechanism.
   - The mode as written also creates PID and mount namespaces and has the runner mount a fresh `/proc` (D11).
   - The evidence covers only user and network namespaces, so the PID and mount half and the `/proc` mount are unverified.

**Claims checked and found true**
- The pool's ticket queue is hub-wide: `Pool.Dir` is `gateslot.Dir(boltDir)` (`internal/hubgeom/gateslots.go:21-22`), and the queue sits under it (`priority.go:68-69`).
- The 32-character `TMPDIR` holds: `runPrefix` is "r" and `runNameLength` is 4 (`internal/lymtemp/run.go:19`, `:26`).
- A `shared_build` tier's build runs under a local lease (`run.go:682-686`).
- `LYM_GATE_SLOT` (`gateslot/pool.go:27`) and `LYM_GATE_TEST_PID` (`watchdog.go:25`) are named correctly.
- The `lym config &lt;module&gt; --set key.sub=` form is used elsewhere, for example `loom --set review.hard_max_bounces=`.
- `runnerCrash` and `stoppedOnSlicePressure` exist.
- Wait records carry no priority and are kept per worktree (`wait.go:22-34`).

**Tool calls**
- Read `lymtemp` run-name constants, the `Pool.Dir` construction and the `runnerCrash` and `stoppedOnSlicePressure` bodies. My context had only the signatures and the review's line cites.
- Read `hubgeom/gateslots.go` and the `config --set` usages, and probed apt's docs for the lock timeout. My context lacked how the pool dir is built and the `--set` key form, and the man page was missing.
- Ran `apt-get --version` and checked `libapt-pkg` for the lock-timeout option, to test the D8 claim; my context had nothing on apt.
