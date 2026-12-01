```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I traced what else reads, calls or describes it.

**Per change: the set found, and whether it is covered**

- **`farmEnv` takes a session argument (`internal/gatecli/farmattempt.go`).**
  - Covered: the one caller, `farmRunRequest`; `TestFarmRunRequest`; and the integration row at `farmattempt_integration_linux_test.go:281`, which sets `sessionEnv=GOFLAGS=-v` and still holds, because the tier's `GOFLAGS` differs from the session's.
  - The `farmRunRequest` doc comment and `internal/gatecli/doc.go:432-434` were updated. Both describe the new behaviour in a way `internal/envconfig/doc.go` contradicts (finding 2).
- **`FinalEnv`, `Attempt.Final` and `Attempt.TierOnlyLogs` (`internal/gaterun`).**
  - Covered: the one producer, `farmserve.runRequest`; the `gaterun` package doc; `TestFinalEnvApply`.
  - `PrebuildLym`'s exported signature is unchanged. Its callers (`gatecli/tierrun.go:627`, `gatecli/copies.go:68`) pass a nil env and `""`.
  - `Lease.InheritEnv(nil)` returns only `LYM_GATE_SLOT`, so it does not collide with the `GOFLAGS` handling.
- **The spawn-line messages "spawning tier command" and "spawning go build of lym".**
  - Readers: `runner_integration_linux_test.go:262` (covered) and `docs/research/gate-cpu-study.md:318`, a measurement report and so exempt.
  - `cmd/testtiming`'s own prebuild line is separate code. Covered.
- **The runner's environment (`farmserve/runner.go`).**
  - Covered: `farmserve/doc.go:97-110` was updated; `TestRunnerMode` was rewritten.
  - The old assertion that a sent `PATH` is overridden was dropped. That is a licensed behaviour change (D11: base `PATH`, then the sent entries), not a loosened check.
  - The "no go on its PATH" sentence at `farmserve/doc.go:110` still holds.
- **The log file in the RAM root.**
  - Covered: `lymdirs.FarmLogName`, which follows `PATTERN-lym-files`; `TestServerReusesItsRAMRoot`, whose wanted entries now include the log; `farmserve/doc.go:22-24`; the `serve.go` and `cmd/lymfarm` docs; `launch.log` and `runsession.startRunner`.
  - The listing at `runsession_integration_linux_test.go:274` reads the run directory, not the root, so it is unaffected.
  - The `internal/logger` contract leaves the doc claim open (finding 1).
- **`LimitCoreDumps` and `installRunFilter`.**
  - Covered: callers `cmd/lymfarm/main.go:113` and `namespace_linux.go:221/224`; the stub in `namespace_other.go`.
  - The build constraint set leaves a gap (finding 4).
- **`PATTERN-gate-farm`.**
  - The declared text landed verbatim at `PATTERN.md:40`.
  - It meets the format in `internal/pattern/doc.go`: the background link is optional, and `(test)` is backed by `internal/farmwire/route_enforcement_test.go`.
  - No `pattern/` file is needed.
- **Commit messages.**
  - The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is required.
  - The commit `965405529 fix:` fixes no bug the answer key asks about.

**Findings**

1. **MEDIUM, consistency.** `internal/farmserve/ramroot.go:33-34` (`openLog` doc), `internal/farmserve/doc.go:22-23` and `cmd/lymfarm/main.go:10` say that no line of the server's log reaches a disk.
   - `logger.SetOutput` redirects only the stderr half. Its doc says it "leaves the durable sink untouched" (`internal/logger/logger.go:373-375`).
   - Every Info-and-above record still goes to the durable trace file in `&lt;anchor&gt;/.lym/logs` whenever the process's cwd resolves to a lym worktree (`internal/logger/sink.go:152-171`).
   - Nothing in farmserve calls `SetDurableSinkDir` to keep that sink in RAM.
   - Lines logged before `openLog` and on its failure path go to the process's stderr.
   - The claim is unconditional; the logger's contract makes it conditional.
2. **MEDIUM, consistency.** `internal/gatecli/farmattempt.go:85-88` and `internal/gatecli/doc.go:432-434` say the sent env carries "the hub env module's and the tier's entries and the gate's own". The change description repeats this.
   - `internal/envconfig/doc.go:1-2,12-13` says lym exports the module's variables, and the build-server switches, to every process it starts for the hub, strand panes included.
   - So a strand session holds those entries unchanged, and `farmEnv` leaves them out. This session's env shows `GOFLAGS=-trimpath`, `MSBUILDDISABLENODEREUSE=1` and `DOTNET_CLI_USE_MSBUILD_SERVER=0`.
   - The claim and the D11 text it restates are false for the usual caller.
3. **LOW, consistency.** `_lym/landing/summary.md` ("A sent PATH wins…") says that "only a hub env or tier env `PATH` reaches the farm".
   - `internal/envconfig/doc.go:15` says `LoadConfig` refuses `PATH`, so a hub env `PATH` cannot exist. Only a tier env `PATH` can reach the farm.
4. **LOW, design.** `internal/farmserve/sandbox_linux.go:581` uses `nativeAuditArch`, which only `sandbox_linux_amd64.go` and `sandbox_linux_arm64.go` define. `foreignSyscallBit` is likewise defined only there.
   - Before this diff `farmserve` compiled on every Linux architecture. Now it fails to compile on `linux/386`, `arm`, `riscv64` and the rest, and so do `cmd/lymfarm` and `internal/farmwire`'s tests, which import it.
   - Neither file nor the package doc names this platform bound.

**Tool calls**

1. Grepped the repo for the changed symbols, messages and entry name, to find callers and readers beyond the manifest.
2. Read `gatecli/farmattempt_integration_linux_test.go:255-320` and grepped the farmlisten, farmwire and gateslot docs, to check the `sessionEnv` row and whether the docs describe the farm env.
3. Grepped `docs/`, `pattern/` and the package docs for "farm", to find rule documents and docs describing the changed behaviour.
4. Read the farm lines of the lymdirs doc, `docs/overview.md`, `PATTERN-gate-slot.md` and the gatecli doc, to check for stale descriptions.
5. Grepped `farmserve/doc.go` for log and env text and the tests that list RAM root entries, to find text and asserts the new log file affects.
6. Read `runsession_integration_linux_test.go:262-298` and the `launch{` sites, to check whether a test lists the RAM root and would now see the log.
