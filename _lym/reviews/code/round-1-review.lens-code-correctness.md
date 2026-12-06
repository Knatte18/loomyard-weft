```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: checking each function, branch and error path the diff changes by running one concrete case through it.

**Cases run:**
- `startInNamespaces` (`internal/farmserve/launch.go:121`):
  - Nested start returns nil: it returns nil after one call. Correct, and unchanged.
  - Nested start returns an error wrapping ENOENT: `refusesUserNamespace` is false, so it returns that error unchanged after one call. Correct, and unchanged.
  - Nested start returns an error wrapping EPERM, fallback returns nil: it logs a warning, calls `start(false)` and returns nil. Correct, and unchanged.
  - Nested start returns an error wrapping EPERM, fallback returns an error wrapping EACCES: it returns the two-`%w` error. `errors.Is` matches EPERM and EACCES, and the text names both errors. Correct.
  - Nested start returns EPERM, fallback also returns EPERM: `errors.Is(err, EPERM)` is still true. No caller re-tests the combined error with `refusesUserNamespace`. Correct.
- `probeNamespaces` (`probe.go:222`) when the combined error comes back:
  - `err != nil`, so it skips `cmd.Wait()`; `cmd` belongs to the failed second start and is never touched.
  - It returns `a runner's namespaces, mount steps or seccomp filter failed: in a user namespace of its own: …; in the server's user namespace: …: &lt;stderr&gt;`. stderr is empty because neither process reached exec.
  - The `TestStartProbes` row `ANamespaceStepThatFailsRefuses` matches with `strings.Contains` on the prefix, so it still holds. Correct.
- `startRunner` (`runsession.go:323`) when the combined error comes back:
  - The only caller (`runsession.go:261-265`) logs the error and returns `RunResult{}, false`. No caller matches error text or calls `errors.As`.
  - When `exec.Cmd.Start` fails it closes its own stdin pipe ends, so no descriptor is left open on either attempt. Same as before the change. Correct.
- `lymbin.StartFarm` (`farm_linux.go:31`) after the refactor:
  - Setsid, Cloneflags, uid and gid mappings and AmbientCaps are the same as at the base.
  - Stdin, Stderr and WaitDelay are now set in `startFarmProcess` with the same values.
  - The `Fatalf` text, the start log line and `endFarmOnCleanup` are the same. Correct.
- `lymbin.StartUnprivilegedFarm` (`farm_linux.go:49`) when `cmd.Start` fails (for example, a missing `bash`):
  - The Fatalf blames a host that refuses an unprivileged user namespace, but this start clones no user namespace. That misreports the cause: **finding 1**.
- `startFarmProcess` given nil-free attributes: the success path and the cleanup path behave as the code did before the refactor. Correct.
- `export_test.go` `StartInNamespaces`: a zero `launch{}` is enough, since `startInNamespaces` never reads `l`. Correct.

**Findings:**

1. **LOW, design.** Location: `internal/testkit/lymbin/farm_linux.go:59`.
   - Summary: when `StartUnprivilegedFarm` cannot start its process, the shared `Fatalf` in `startFarmProcess` says "the test needs a host that allows an unprivileged user namespace". That process creates no namespace, so the failure message names a cause that cannot apply.
   - Evidence: `farm_linux.go:49-51` passes `&amp;syscall.SysProcAttr{Setsid: true}`, and `farm_linux.go:58-60` holds the `Fatalf` text that both helpers share.

No other correctness finding: the success path and the non-refusal path return exactly what they returned before.

Tool calls:
- `grep` and `grep -A` on `runsession.go` for the caller of `startRunner` and how it handles the error, plus a search of `internal/farmserve` for ambient-capability handling. The manifest held `startRunner` but not its caller at `runsession.go:261`.

I created no throwaway repositories.
