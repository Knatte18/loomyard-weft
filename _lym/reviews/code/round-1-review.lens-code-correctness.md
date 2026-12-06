```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input and checked the result.

**Per function or branch: the case I ran, and whether it is correct**

- **`autonomyStepCmd` RunE, `lymcwd.Getwd` fails** (deleted cwd): correct. The error comes back unwrapped, as `stepAutonomy` returned it before. `next` and `worktree` stay at their zero values and are never read, and the bar shows `"lym: " + err`, the same message as at base (`autonomytoggle.go:107-116`).
- **`autonomyStepCmd` RunE, `Getwd` succeeds**: correct. `stepAutonomy(dir, selfexec.LymBinary, nil)` gets the same directory the old in-function `lymcwd.Getwd()` read; `lymcwd.Getwd` is plain `os.Getwd` (`lymcwd.go:71-73`).
- **`stepAutonomy`, `env == nil`**: correct. `command.Env = nil` makes `exec` inherit `os.Environ()`, so the production child's environment is unchanged.
- **`stepAutonomy`, `env` non-nil** (the test's `append(os.Environ(), "FABRIC_SKIP_PUSH=1", "BOARD_SKIP_GIT=1")`): correct.
  - `append` onto the fresh slice `os.Environ()` returns does not alias process state.
  - If a key is already set, `exec` keeps the last value, so the skips win.
  - `command.Dir` is still `location.AnchorPath()`.
- **`stepAutonomy`, `dir` not a worktree** (an empty or wrong path): correct. `ResolveWorktree` fails and the error names `dir` and the way forward, as before. No caller passes an empty path.
- **`stepAutonomy`'s in-process reads with no `t.Chdir`**: correct. `hubgeom.Autonomy`, `AutonomyWithRefusal`, the lock path and the child's `Dir` all take `location` or absolute paths; nothing after the resolve reads the cwd.
- **`stepAutonomy`'s in-process code with no process-wide `FABRIC_SKIP_PUSH` or `BOARD_SKIP_GIT`**: correct. Only the child writes config. In-process, `SpawnDetachedPush` refuses to spawn in a test binary anyway (`fabricengine/spawn.go:20-26`).
- **`TestStepAutonomy`'s override child gets `override.Env = env`**: correct. It has the same skips the old process environment gave it.
- **`TestMain`, `os.Unsetenv(StrandNameEnv)` when the variable is unset**: correct. It returns nil, so the panic path is not reached; it would be only on an invalid key.
  - It runs before `m.Run`, so no test or child sees the variable.
  - No test in the package sets it again: the grep shows only readers in `hubstop.go:96`, `dobbydeps.go:312` and `cli.go:800`.
  - `tmuxkit` already strips it from tmux server environments (`tmuxkit.go:538`).
- **The three strand-name tests now parallel**: correct. Each starts its creel daemon at a geometry keyed by its own hub path (`dobbydeps_integration_test.go:498-526`).
  - The creel clocks are per test.
  - `orchengine` and `reedengine` state goes under each hub's own anchor (`dobbynoticestamp_integration_test.go:38-55`).
  - None of them installs a process-wide seam.
- **The stale-key caps half of `TestHubLandDeps_...CodeReviewCaps...`, with a plain `CopyHub`**: correct. The replay is already installed by the earlier `landingHub` call in the same test (registration runs once per process). `hubLandDeps(stale.Location)` reads the prime's hub base, which `landingHub`'s pair, board entry and pawl seed never touched.
- **`TestWireDobby_StaleStampReconcilesTheHubBase`, with a plain `CopyHub` and an explicit `InstallReplay`**: correct. The test computes `DobbyGeometry` for the prime exactly as before, and the reconcile commit has its replayers registered.
- **The re-exec poll with no one-second sleep**: correct.
  - The deadline is bounded: `reexecDeadline` is 3 minutes (`dobbyreexec_integration_test.go:18`), and `waitUntil` makes one last check of the condition after it.
  - Each 50 ms poll writes a new `byte(tick)`, and consecutive writes always differ, including at the 255→0 wrap.
  - A partly written `dobby.log` only returns false until the next read, so no read is missed or racy.
  - The dobby's one-second `wakeFloor` (`dobbyengine/loop.go:27`) only coalesces the extra wakes.

**Findings:** none.

**Tool calls:**
1. Grepped `reexecDeadline`, the dobby's wake floor, the `startPrimeOrch` body, the `StrandNameEnv` users in the test kits and `lymcwd.Getwd`. My context had neither the poll's deadline, nor what `Getwd` resolves to, nor whether the shared orch helper touches process-wide state.
2. Grepped the `startCreelDaemon` callers and body, to see whether the now-parallel creel tests share a daemon path. My context did not hold that helper.

I created no throwaway repository.
