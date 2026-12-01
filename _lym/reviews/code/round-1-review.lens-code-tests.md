```yaml
lens: code-tests
outcome: reported
```

Restating my task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. `gaterun.FinalEnv.Apply` (Set, Unset, GoFlags after the last GOFLAGS, empty set): pinned by `TestFinalEnvApply` in `internal/gaterun/finalenv_test.go`.
2. `Attempt.Final` applied to each command after the tier env and the prebuilt entry: pinned by the `TestRunnerMode` environment row (the `GOFLAGS`, `HOME`, `GOCACHE` and run-marker overrides).
3. `Attempt.Final` applied to `BuildEnv`, and the prebuild's environment (base PATH plus the final set): **none**. No farm or gaterun test sends `Prebuild: true`. A grep for `Prebuild` in the test files of farmserve, gaterun and gatecli found no request that sets it.
4. The tier-only spawn line of tier commands (`Command.TierOnlyLog`): pinned by the spawn-line check in the `TestRunnerMode` environment row.
5. The tier-only spawn line of the prebuild's `go build` (`prebuildLym`'s `spawnTier`): **none**, for the same reason as item 3.
6. The runner's environment (base PATH, `XDG_*`, `GOTMPDIR`, `GOPROXY`, `GOSUMDB`, `GOTOOLCHAIN`, `GOTELEMETRY`, `-mod=readonly`, `XDG_RUNTIME_DIR` removed, marker, slot, runner env kept out, sent entry kept): pinned by the `TestRunnerMode` environment row.
7. A sent `PATH` wins over the base PATH: **none**. The row sends no PATH. The old row sent `PATH=/elsewhere` and asserted the opposite.
8. The caller leaves out session entries it holds unchanged (`farmEnv`): pinned by `TestFarmRunRequest`, with the `SESSION_ONLY` and `Y` rows.
9. The filter refuses `AF_VSOCK`, `io_uring_setup` and x32 on amd64: pinned by the `TheFilterAndTheCoreLimitBoundEveryCommand` row through the probe's lines.
10. The filter refuses another audit architecture (i386 `int 0x80` on amd64, AArch32 on arm64): **none**.
11. The `setrlimit` RLIMIT_CORE skip: pinned only when the test's hard limit is at least 1. Under a hard limit of 0, which the summary says the gate has, no assertion fails without the rule.
12. A `prlimit64` that sets RLIMIT_CORE with a null old limit returns 0: **none**. The probe makes only the call that also asks for the old limit.
13. A `prlimit64` that sets RLIMIT_CORE and asks for the old limit fails with EPERM: the probe row, but only in a run whose hard limit allows 1 (see finding 2).
14. `LimitCoreDumps` sets 1 in the runner: the same row, with the same `1 1` / `0 0` split.
15. `LimitCoreDumps` in `lymfarm serve`, and the hard-limit fallback below 1: **none** for the serve call. The fallback is reached only implicitly, through the `0 0` expectation.
16. `installRunFilter`'s TSYNC across threads and its failure paths: no direct row. Every probe call runs in a child, which covers inheritance only.
17. The server's log in the RAM root (`openLog`): `TestServerReusesItsRAMRoot` pins that the file exists. No test pins that the server's log lines or its runners' stderr reach the file, or that its mode is 0600.
18. The runners' stderr goes to the server's log (`launch.log` in `runSession.startRunner`): **none**.
19. The commands' output stays out of the runner's log: pinned by the `SENT_ONLY` check of the `TestRunnerMode` environment row.
20. `TestFarmRunRoute`, the PATTERN-gate-farm check: it is a test itself, not a behaviour under test.

**Findings**

1. MEDIUM, design — `internal/farmserve/runner_integration_linux_test.go:458-468` (the `TheFilterAndTheCoreLimitBoundEveryCommand` row).
   - The row admits the failure its name rules out: when the test's own hard core limit is 0, it expects `core=0 0`.
   - D11's criterion "has RLIMIT_CORE 1, which still reads 1 after a command sets it to 0" then goes unchecked.
   - Under that limit, `ulimit=0` also passes whether or not the filter skips `setrlimit`, so the skip rule is never seen.
   - The summary says the gate shell has a hard limit of 0, so under the gate the row only ever runs this weak branch.
   - Evidence: the diff's `core := "1 1"; if own.Max &lt; 1 { core = "0 0" }`, and `_lym/landing/summary.md:54-55`.

2. MEDIUM, design — the `prlimit64-with-old` probe row (`internal/farmserve/testdata/seccompprobe/main.go:38-39`, asserted in `runner_integration_linux_test.go:470`).
   - Under a hard limit of 0 the probe asks to raise the hard limit to 1. Without CAP_SYS_RESOURCE the kernel refuses that with EPERM whether or not a filter is installed.
   - So `prlimit64-with-old=refused` passes with no filter rule, which contradicts the summary's claim at `_lym/landing/summary.md:56`.
   - The probe should set a limit at or below the current hard limit (for example `{0,0}`), so that only the filter yields EPERM.

3. MEDIUM, design — the prebuild path under `TierOnlyLogs` and `Final` (`internal/gaterun/attempt.go:93-102`, `internal/gaterun/prebuild.go:72-76`, `internal/farmserve/runner.go:156-162`).
   - No test sends a farm request with `Prebuild`, so nothing pins three behaviours: `Final.Apply` on `BuildEnv`, the build's tier-only spawn line (a D11 clause names it), and the build's run settings (`GOCACHE` in the RAM root, `-mod=readonly`).

4. MEDIUM, design — the farm server's log destination (`internal/farmserve/ramroot.go` `openLog`, `internal/farmserve/runsession.go:181-183`).
   - No test asserts that a server log line or a runner's stderr lands in `lymfarm.log` rather than on the server's stderr.
   - `TestServerReusesItsRAMRoot` checks only that the file name is present (`ramroot_integration_linux_test.go:114`).
   - D11's "logs stay in the RAM root" is therefore unpinned: reverting `logger.SetOutput(file)` or the `cmd.Stderr = s.launch.log` line would still pass.

5. LOW, design — filter branches no row reaches (`internal/farmserve/sandbox_linux.go` `runFilter`).
   - A foreign audit architecture (i386 on amd64): the arch-mismatch jump is untested.
   - A `prlimit64` that sets RLIMIT_CORE with a null old limit should return 0 without running: no row.
   - A `prlimit64` read (null new limit) should be allowed: no row.

6. LOW, design — a sent `PATH` wins over the runner's base PATH (`internal/farmserve/runner.go:137`, `replaceEnv(baseEnv, request.Env)`).
   - The summary names this as a design decision (summary.md:57-58), but no row sends a PATH.
   - The old row sent `PATH=/elsewhere` and pinned the reverse. Its removal leaves this precedence unpinned.

7. LOW, design — `LimitCoreDumps` in `lymfarm serve` (`cmd/lymfarm/main.go:113-116`).
   - No test reads the server's RLIMIT_CORE, so D11's "for the server" clause is unpinned.

Tool calls:
1. Read `runRequestOf` and grepped the test files for TierOnly, prebuild, log and core-limit tests, because the manifest lacked the test helpers and the test inventory.
2. Grepped farmserve, gaterun and gatecli tests for `Prebuild`, RLIMIT_CORE and log assertions, to confirm which behaviours no test covers.
