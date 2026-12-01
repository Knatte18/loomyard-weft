```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I checked what reads or describes it.

Per change, the set found and whether it is covered:
- **`runEnvKey` / `LYMFARM_RUN` removed** (`runner.go`, `runsession.go`): no reference is left in Go, md, yaml or sh outside `_lym`. The runner test's `runEntry` was removed with it. Covered.
- **`killRunProcesses` and the `proc.SignalGroup` / `PIDsWithEnv` / `ConfigureGroupKill` calls removed from farmserve**: the helpers still have other callers (`internal/beamcli/dobbydeps.go:532`, `internal/gitexec/gitexec.go:314`, `internal/testcover/runner.go:269`). No dead code is left. Covered.
- **`lymfarm run` reworked into init, plus the new `commands` mode** (`cmd/lymfarm/main.go`): the package doc and `exitUnknown` are updated, and no test asserts the usage text. `docs/overview.md:298` and `:316` still say the `run` mode "runs one attempt". That stays loosely true, since init runs the attempt through `commands`. Covered.
- **`runSession.runner` replaced by `launch`**: the callers are `connection.go:179` and `newLeasedSession` in the runsession test. Both are updated. Covered.
- **`connection.go:181` reads `c.dialer.root.owner`**: `startRun` needs `run.dir.path != ""`, which only a grant from a non-nil root sets (`dial.go:33`: nil root, "sched grants nothing"). No nil dereference. Covered.
- **`lymbin.StartFarm` now grants `CAP_NET_ADMIN`**: the lymbin exemption in `pattern/PATTERN-test-isolation.md:195-198` ("start a built lymfarm … in an unprivileged user and mount namespace") still describes it. Covered.
- **New `farmkit.ProcessesNaming`**: used by the farmlisten and gatecli tests. It overlaps `tmuxkit.Pids`/`ProcArgv` and the farmserve-local `processesWhere`. Not covered; see F1.
- **New `farmserve` test helpers** (`processesWhere`, `startedAs`, `readMarker`, `heldSleep`, `ownPID`, `strayingSleep`): `export_linux_test.go` exposes them to the external runner test, and they have no build tag mismatch. Covered, except the duplication in F1.
- **New `lymdirs.FarmGoDir`**: the only reader is `serve.go:192`. The existing `FarmGoDirName = "go"` (`dirs.go:239-240`) also calls itself "the Go directory on the farm machine, which holds the Go installation a run uses", so two constants claim one concept. Not covered; see F2.
- **`FarmInstallDir` doc gains "readable by root alone"**: `prepareInstallDirs` matches it. Covered.
- **The runner now reaps with `wait4(-1)`** (`namespace_linux.go`, `reapUntil`): checked against `pattern/PATTERN-child-processes.md:63`. Not covered; see F3.
- **The gatecli rig passes `-test-shared-userns`**: the only reader of that flag is `cmd/lymfarm/main.go:100`. The low-free-space resize is at `internal/gatecli/farmattempt_integration_linux_test.go:49`. Covered.
- **Commit messages of the range**: none carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. `4ef3ef5f0` states its cause in prose, and no trailer names an unknown entry. Nothing to judge under "Commit messages and departures" beyond F3.
- **Declared PATTERN changes**: the directive declares none, so there is nothing to land.

Findings:

- **F1 — BLOCKING, consistency.** Location: `internal/farmserve/runsession_integration_linux_test.go:173-200` (`processesWhere`) and `internal/testkit/farmkit/farmkit.go:188-210` (`ProcessesNaming`).
  The diff adds the same `/proc/[0-9]*/cmdline` scan twice: once in the farmkit kit and once per package in farmserve's tests. The farmserve tests already import farmkit (`namespace_integration_linux_test.go`). Test support shared across packages has to live once in a kit, and is never duplicated per package.
  Evidence: `pattern/PATTERN-test-isolation.md` "Testkit" ("It is never duplicated per package"); diff 004 lines 188-210; diff 007 lines 13-31.
  Fix: give `farmkit` one predicate-taking scan, used by farmserve, farmlisten and gatecli.

- **F2 — LOW, consistency.** Location: `internal/lymdirs/dirs.go:189-191` beside `:239-240`.
  The new `FarmGoDir` doc and the existing `FarmGoDirName` doc both describe "the Go directory on the farm machine". Nothing says how they relate, and `FarmGoDirName` has no Go reader.
  Evidence: `dirs.go:239` ("FarmGoDirName is the name of the Go directory on the farm machine, which holds the Go installation a run uses").

- **F3 — BLOCKING, consistency.** Location: `internal/farmserve/namespace_linux.go`, `RunInit` / `reapUntil` (diff 003 lines 647-683).
  `RunInit` starts the commands process with `cmd.Start()` and never calls `cmd.Wait` or `proc.Reap`. It waits through a raw `syscall.Wait4(-1, …)`. The PATTERN rule names `cmd.Wait` or `proc.Reap` as the ways a starter waits, and no `Pattern-Departure:` trailer covers this. The summary does give a reason ("Reaping with `wait4(-1)` … would steal their statuses"), but that is not a recorded departure.
  Evidence: `pattern/PATTERN-child-processes.md:63`.
  Judge whether the literal wording binds here, since the child is waited for.

Tool calls:
1. Grep for the removed or added symbols and docs (`LYMFARM_RUN`, `ProcessesNaming`, `processesWhere`, `FarmGoDirName`, `-test-shared-userns`, `CAP_NET_ADMIN`), because the manifest held no repository-wide search for their readers.
2. Grep for the other callers of `proc.PIDsWithEnv` / `SignalGroup` / `ConfigureGroupKill`, and for the pattern and docs entries naming farmserve, to see whether the removal left dead code or stale rule text.
3. Read `docs/overview.md`'s farm lines, the lymfarm section of `PATTERN-cli-cobra`, and the reap rule in `PATTERN-child-processes`, because the manifest lacked those rule and doc texts.
4. Grep for tests asserting the lymfarm usage message, to check whether the changed `exitUnknown` text has any asserting reader.
