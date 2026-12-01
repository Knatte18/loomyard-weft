```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the Goal points of the decision record and the record's `Added after Discussion` entries.

**Per change, the decision it traces to**

- **C1 — seccomp filter.** Traces to Goal "no_new_privs and the seccomp filter every process of the run inherits".
  - Files: `sandbox_linux.go`, `sandbox_linux_amd64.go`, `sandbox_linux_arm64.go`; `installRunFilter` and `runFilter`; the `RunInit` call in `namespace_linux.go`.
  - The filter refuses AF_VSOCK, io_uring_setup and non-native ABIs, and holds the setrlimit and prlimit64 rules for RLIMIT_CORE.
- **C2 — core limit of 1.** Traces to Goal "RLIMIT_CORE at 1 for the server, the runner and its tree".
  - Code: `LimitCoreDumps`, the stub in `namespace_other.go`, the call in `lymfarm serve` and the call in `RunInit`.
  - The EPERM fallback that keeps a hard limit of 0 (commit 8c0543ba) traces to none (see F1).
- **C3 — caller env.** Traces to Goal "the environment the caller sends with session-inherited entries left out".
  - Code: `gatecli` `farmEnv` and its session argument, the `farmRunRequest` doc and `gatecli/doc.go`.
  - Forced: the `TestFarmRunRequest` rows.
- **C4 — runner's environment.**
  - `runSettings` and the base PATH in `runner.go` trace to Goal "the runner's PATH, HOME, TMPDIR, GOTMPDIR, XDG_*, GOCACHE, GOMODCACHE, GOPROXY, GOSUMDB, GOTOOLCHAIN=local and GOTELEMETRY" and to "GOPROXY points at the file proxy … GOSUMDB is off".
  - The pid marker and `lease.InheritEnv` in `Set` trace to Goal "the run marker and slot replaced".
  - `sessionBusEnv` as `Unset` (removing `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`) traces to none (see F2).
  - Forced: the refusal message now reads `os.Getenv("PATH")` because the local `path` variable is gone.
- **C5 — final override set.** Traces to Goal "gaterun's final override set applied after the tier env and the test-cache-off GOFLAGS rewrite with -mod=readonly appended" and to "Exports: gaterun's final override set".
  - Code: `gaterun.FinalEnv`, `finalenv.go`, `Attempt.Final` and its application in `RunAttempt`, and `runGoFlags`.
  - Forced: `TestFinalEnvApply` and the `gaterun/doc.go` paragraph.
- **C6 — tier-only spawn lines.** Traces to Goal "runner-mode spawn lines naming the tier alone".
  - Code: `Attempt.TierOnlyLogs`, `Command.TierOnlyLog`, and the split of `PrebuildLym` into an exported wrapper over `prebuildLym`.
- **C7 — logs in RAM.** Traces to Goal "the logs kept in the RAM root".
  - Code: `ramRoot.openLog`, `lymdirs.FarmLogName`, `launch.log`, the stderr choice in `runSession.startRunner`, and the call in `prepareRAMRoot`.
  - Forced: the expected entries in `TestServerReusesItsRAMRoot`.
- **C8 — PATTERN entry.** Traces to "Delivers: PATTERN-gate-farm in PATTERN.md with its check".
  - Files: the `PATTERN.md` line and `internal/farmwire/route_enforcement_test.go`.
- **C9 — doc updates.** Forced by C1, C2, C4, C5 and C7.
  - Files: `cmd/lymfarm/main.go` doc, `farmserve/doc.go` and the `serve.go` `Run` doc.
- **C10 — test rewiring.** Forced by C1, C2, C4, C6 and C7.
  - Changes: `TestRunnerMode` rewritten, the new filter and core-limit row, the `testdata/seccompprobe` probe, and log capture plus the `complete` helper in `startRunner`.

**Per decision, the changes that build it**

| Goal point or entry | Changes |
|---|---|
| no_new_privs + seccomp filter | C1, with tests in C10 |
| RLIMIT_CORE at 1 | C2 |
| Caller env without session-inherited entries | C3 |
| Runner's PATH, HOME, TMPDIR, GOTMPDIR, XDG_*, Go settings | C4 |
| Run marker and slot replaced | C4 |
| Final override set after tier env and GOFLAGS rewrite, `-mod=readonly` | C5 and C4 |
| Logging without commands' output; spawn lines name the tier | C6, with the log assertion in C10 |
| Logs kept in the RAM root | C7 |
| GOPROXY file proxy, GOSUMDB off | C4 |
| Delivers PATTERN-gate-farm with its check | C8 |
| Exports gaterun's final override set | C5 |
| Added: Septim recordings for D9, D11 and the stand-ins | None. Those recordings feed D9's stand-in tests, which this Goal does not take; no change is owed. |
| Added: Septim runs Ubuntu 26.04 | None. It is about setup and apt answers, which are outside this Goal; no change is owed. |

Every Goal point has at least one change that builds it.

**Findings**

- **F1 — LOW, scope.**
  - Location: `internal/farmserve/sandbox_linux.go` `LimitCoreDumps`, the EPERM branch.
  - Summary: the fallback keeps a hard core limit below 1 (0 as soft and hard) instead of setting 1. The Goal asks for RLIMIT_CORE at 1 for the server, the runner and its tree, and nothing in it licenses a limit of 0 in any mode. No `Pattern-Departure:` trailer covers it.
  - Evidence: diff 003 lines 529–546; commit 8c0543ba's message; decision record line 5 (Goal) and line 47.
- **F2 — NIT, scope.**
  - Location: `internal/farmserve/runner.go:34-35` and `:128`, `sessionBusEnv` used as `FinalEnv.Unset`.
  - Summary: the runner now strips `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS` from every build and command. The Goal asks the runner to set `XDG_*`, not to remove the session-bus variables. The caller already drops both through `farmDroppedEnv` (`internal/gatecli/farmattempt.go:30`), so this second removal traces to no Goal point. The change description defends it ("XDG_RUNTIME_DIR is removed, not redirected"), but that is the writer's own claim and the amended entry does not ask for it.
  - Evidence: diff 003 lines 171–172 and 217; decision record line 5; summary.md lines 59–61.

I made no tool calls.
