# Card 11 — farm-starter

**Create:**
- `lymnet/testkit/farmstart/doc.go`
- `lymnet/testkit/farmstart/install.go`
- `lymnet/testkit/farmstart/role.go`
- `lymnet/testkit/farmstart/jobs.go`
- `lymnet/testkit/farmstart/start_linux.go`
- `plan:lymnet/testkit/farmstart#Install` -> `func Install(tb testing.TB) string`
- `plan:lymnet/testkit/farmstart#CopyExecutable` -> `func CopyExecutable(tb testing.TB, src, dst string)`
- `plan:lymnet/testkit/farmstart#Run` -> `func Run(bin, dir string, extraEnv []string, timeout time.Duration, args ...string) (stdout, stderr string, exitCode int, err error)`
- `plan:lymnet/testkit/farmstart#StartFarm` -> `func StartFarm(tb testing.TB, argv []string, stdin []byte, stderr io.Writer) *exec.Cmd`
- `plan:lymnet/testkit/farmstart#StartUnprivilegedFarm` -> `func StartUnprivilegedFarm(tb testing.TB, argv []string, stdin []byte, stderr io.Writer) *exec.Cmd`
- `plan:lymnet/testkit/farmstart#RoleEnv` -> `const RoleEnv = "LYMNET_TEST_ROLE"`
- `plan:lymnet/testkit/farmstart#ServeRole` -> `func ServeRole(farm func(args []string) (code int, served bool))`
- `plan:lymnet/testkit/farmstart#Jobs` -> `type Jobs struct`

**Edit:**
- `internal/testkit#kitDeniedImports`
- `internal/testkit#testkitFindings`
- `internal/testkit#TestTestkitFindings`
- `internal/testkit/doc.go`
- `plan:cmd/lym#TestFarmRunRoute`
- `cmd/lym#bannedTokens`
- `pattern/PATTERN-test-speed.md`
- `pattern/PATTERN-test-isolation.md`
- `docs/overview.md`

**Uses:**
- `internal/testkit/lymbin#StartFarm`
- `internal/testkit/lymbin#StartUnprivilegedFarm`
- `internal/testkit/lymbin#InstallFarm`
- `internal/testkit/lymbin#RunWithEnvSplit`
- `internal/gaterun#FinalEnv.Apply`
- `internal/gaterun#RunAttempt`

**After:**
- `2-spawn-lifecycle`
- `5-module-log`
- `10-job-interface`

**Intent:** Add the module's starter package, the counterpart of `internal/testkit/lymbin`: it starts the farm's programs for the module's tests, which can build no `lym`.

The farm server a test starts is the test binary itself:

- `Install` copies the running test binary to `lym` in a fresh short directory, as `lymbin.InstallFarm` copies a built `lym`.
- `ServeRole` is called first in a `TestMain`, ahead of `testmain.Main`.
  It hands the binary's arguments to `farm`, the farm modes the `TestMain` passes in, and exits with the code of a mode that was served.
  Otherwise it returns and the tests run.
  Arguments whose first word is a farm mode select the role on their own, since the server starts its runners with an environment of `PATH` alone.
  `RoleEnv` selects a helper role by name.
  The role `farm` hands the arguments to `farm`, as a farm mode word does, and ends with exit 2 when no mode served them.
  A name it does not know ends the process with exit 2, so a misspelt role never runs the suite.
- In a role `ServeRole` first hands `netlog` and `spawn` a `log/slog` text handler on standard error, at the level `LYM_LOG_LEVEL` names and Warn without one.
  Its `SetOutput` replaces the handler's writer.
- The starter takes the farm modes as a function and imports no farm server package, so the server's own in-package tests can import it.

`StartFarm` and `StartUnprivilegedFarm` state and keep the rules of the `lymbin` functions of those names: the namespaces and ambient capabilities, the new session, and the end of the process group at cleanup.
They start through `lymnet/spawn`.

`Jobs` is the stand-in of the job interface.
It runs a job's commands directly and in order:

- each in `sh -c` in its directory, in a process group of its own that the end of the context or the timeout kills;
- with the job's overrides applied as `gaterun.FinalEnv.Apply` applies them;
- stopping at the first that fails, with `Started`, `ExitCode`, `TimedOut` and `CommandSeconds` as `gaterun.RunAttempt` reports them, a crash signal as 128 plus its number;
- calling `FirstPassed` once the first one passed;
- logging `farmstart: spawning tier command` with the tier alone through `netlog` before each, as `gaterun` logs its spawn line,
  so the test of the server's log file finds the runner's line there.

`RemovePrebuilt` and `IsPrebuiltHold` use the suffix `.hold` and an exclusive try of that file's lock.
A job with `Guards.Watching` or `Guards.MemoryGuarding` set, or a non-nil `Prebuild`, gets a `Refusal`, since the stand-in models no guard and no prebuild.
The refusal names the stand-in and the way forward: move the test into lym, beside the tests that run `gaterun`.
Of the other `Guards` fields the stand-in applies `PipeWaitDelay` as each command's wait delay and ignores `SamplePeriod`, `BusyQuit` and `MemoryQuit`.

`testkitFindings` changes as D7 asks:

- `lymnet/testkit/farmstart/` alone is exempt from the ban on `os/exec` and `lymnet/spawn` for the module's test support.
- A production file of either module's test support that imports `lymnet/testkit/farmstart` is a spawning finding, so no kit hands another a process start.
  `kitDeniedImports` gains the import for `internal/testkit/`.

`TestTestkitFindings` (tier0) gains three rows: the starter importing `spawn` passes, `netkit` importing the starter fails, and a root kit importing it fails.
They add no measurable time.

`bannedTokens` and the list in `PATTERN-test-speed.md` gain `farmstart.Run`, `farmstart.StartFarm` and `farmstart.StartUnprivilegedFarm`.
`farmstart.Jobs` stays allowed in a `tier0` file, whose tests may hand it on and run no job.

The package gets no test of its own here.
A contract test in lym holds the stand-in to `gaterun` and its refusals, and the farm tests that start through the package hold the starts.

`TestFarmRunRoute`'s allowed list gains `lymnet/testkit/farmstart/`.
`internal/testkit/doc.go`'s paragraph on the module's test support names the starter.
`PATTERN-test-isolation.md`'s Testkit section states the starter, its exemption and its bar on import.

**ImpactSummary:** One new test-support package, and the testkit scan admits it alone; no existing finding changes.
