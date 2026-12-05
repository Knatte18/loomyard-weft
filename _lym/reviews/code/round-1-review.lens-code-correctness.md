```yaml
lens: code-correctness
outcome: reported
```

Task: review the code-correctness lens, tracing each function and branch the diff adds or changes.

**Functions and branches traced**

- `closeInheritedDescriptors` with a listing of {0,1,2,3 (inherited, not CLOEXEC), 4 (the ReadDir fd, now closed), 5 (a CLOEXEC socket)}: correct.
  - 0–2 are skipped.
  - 3 has flags 0 and is closed.
  - 4 answers EBADF and is skipped.
  - 5 has FD_CLOEXEC set and is skipped.
- Same function with a listing that holds only 0–2 plus the listing fd: correct; it returns nil.
- Same function when `os.ReadDir` fails (for example `/proc` is not mounted): correct. It returns a wrapped error, and Restrict aborts before no_new_privs, so the process is left unrestricted and the caller fails.
- Same function when an entry name is not numeric: correct. The `strconv.Atoi` error is skipped on purpose (`restrict_linux.go:84`), and every `/proc/self/fd` entry is numeric anyway.
- Same function when F_GETFD fails with something other than EBADF: correct; it returns an error naming the fd.
- Same function when `unix.Close` fails, for example with EINTR or EIO: it returns an error and Restrict aborts. That is a conservative failure, not a swallowed one: correct.
- Same function with a descriptor number that a concurrent goroutine reuses after the listing fd closed: correct. Go opens it CLOEXEC, so it is skipped.
- `Restrict`'s new early return: correct. The thread lock is still released by the defer.
- Launcher path (`inside.go:194-211`, then `launcher_linux.go:49`): correct. `net.FileConn` dups fd 3 with CLOEXEC and `handed` (fd 3) is closed before Restrict, so the supervisor socket survives the close step. Env drops `LYM_LOG_FILE`, and the durable sink opens and closes per write (`sink.go:283`), so no log descriptor is closed under the logger.
- Attach-client path (`attach.go:263-273`): correct. The `enterAttachScope` client is closed by its defer before Restrict, and stdio is fds 0–2.
- `TestMain` child dispatch (`testmain_test.go`): correct. With the variable unset, `childBodies[""]` is nil, so the suite runs. Set to `write-inherited`, the body runs before `tmuxkit.Main`.
- `writeThroughInheritedDescriptor`: correct.
  - Restrict closes fd 3.
  - `createRuleset` then takes the lowest free number, fd 3, and Restrict's deferred `unix.Close(rulesetFD)` frees it again (`restrict_linux.go:61-62`).
  - So the write to fd 3 answers EBADF.
  - The pass depends on that close but is deterministic.
- `TestRestrictLeavesNoInheritedDescriptorWritable` when the child fails to restrict: correct. The body prints the error and exits 1, and `child.Output` turns that into `t.Fatalf`.
- `TestArea` start with `ExtraFiles {nil, nil, carriedFile}`: correct. The file lands at fd 5 without CLOEXEC; `spawnSupervisor`'s exec passes it on to the supervisor, and `startLauncher` passes it to the launcher.
- `TestArea` descriptor scan (`area_test.go:577-585`): not fully correct; this is finding 1 below.

**Findings**

1. LOW, class `design`, at `internal/areacli/area_test.go:580-585`.
   - The new check throws away the `filepath.Glob` and `os.Readlink` errors.
   - It also has no positive control showing that the carried descriptor reached the start chain, for example asserting that the supervisor (outside the area) still holds `carried`.
   - So the check can pass vacuously: on a readlink refusal, a path-spelling mismatch between `carried` and the kernel's resolved link, or a start chain that dropped fd 5 before the supervisor.
   - Evidence: `area_test.go:580`, `descriptors, _ := filepath.Glob(...)`; `area_test.go:582`, `target, _ := os.Readlink(descriptor)`; `start.go:259-265`, the supervisor inherits fd 5 and never closes it, so a supervisor-side assertion is available.

No other correctness defects. `closeInheritedDescriptors`, the Restrict reordering and both callers behave correctly on every input and failure path traced above.

Tool calls:
1. Read `restrict_linux.go:49-75` and the ruleset-close lines, to confirm the ruleset fd is closed before Restrict returns. The manifest held the diff hunk only, not `createRuleset`'s fd lifetime.
2. Read `cli_test.go:40-54` and `area_test.go:65-80`, to see how `rig.home` and `base` are derived for the readlink comparison. They were not in the manifest.

No throwaway repositories were created.
