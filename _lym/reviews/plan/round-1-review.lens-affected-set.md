```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I list what reads or asserts it, and which cards cover that set.

**Per-change list**

- **Card 4, moving the child files to gaterun.**
  - Readers: `build.go#execution.runBuild` (runTiedChild, newShellChild), `tierrun.go#runInvocations`, `green.go:643#expandPackages` and `prebuild.go#prebuildLym` (runAtLowPriority), `run.go:903#catchTerminatingSignals`.
  - `defaultPipeWaitDelay` is read by `cli.go:42`, `rungate.go:29` and many gatecli tests.
  - Card 4 covers all of these.
- **Card 5, moving the guards and their test files.**
  - Readers: `testRequest.processCapFor` and `memoryGuardFor` (cli.go:236-241); `run.go:173-180` (watchdogApplies, memoryGuardApplies, enclosingGateEnv); `run.go:861#runMarkerEntry`; `build.go:56,63`; tierrun.go's `runStops` users; `doc.go:643`; `cmd/lym/daemonwakeups_test.go:38-39`; `pattern/PATTERN-daemon-wakeups.md:49,52`.
  - Tests: `tierrun_test.go:300-540` (TestRunTierProcessCap, TestRunTierMemoryGuard), `tierrun_test.go:704-715,780`, `tierrun_memorycap_linux_test.go:290`, `test_integration_test.go:305,403,1257,1534,2727` (enclosingGateEnv).
  - Card 5 covers all of these except the test helpers in findings 2 and 3 below.
- **Card 6, moving prebuild and the stray-file check.**
  - Readers: `prebuild_test.go` (storePrebuilt, copyIntoPlace, refreshStored, prebuiltRetention, all moving with the file), `strayfiles_test.go:47-108` (deleted tests), `strayfiles_test.go:114` (stays; uses runGreenAware only), `tierrun.go:112`, `copies.go:64`.
  - `docs/research/speed/gate-fixed-cost-2026-11-27/report.md:115` names the old path, but it is a measurement report, so it is exempt.
  - Card 6 covers all of these.
- **Card 3, the `gate.farm.*` keys.**
  - Readers: the configreg classification test, `TestLoadConfig`, the gateslot doc, `template.yaml` and `docs/overview.md`.
  - No other gate key list found: `contracts/specs/loom-plan-spec.md` and gatecli's doc and keynames name other keys only.
  - Card 3 covers all of these.
- **Card 2, the runproc role.**
  - Readers: `end.go:100#subjectPassSpared`, `doc.go:53`, `end.go:88`, `TestEndSubject_…`.
  - Analog users are `slackcli/wiring.go:395` and `slackengine/start.go:147`, which need no change.
  - Card 2 covers all of these.
- **Card 15, the status envelope's `farm` object.**
  - Readers: `test_integration_test.go:1373,1432`, which decode `in_hub` only, so an added key breaks nothing; `docs/overview.md`.
  - Card 15 covers all of these.
- **Card 14, the deploy refactor.**
  - The drift guards in `tools/deploy/main_test.go:202-260` pin the ldflags path and `lymMainPackage`, not the build line, so they keep passing.
  - No doc found that says deploy installs `lym` alone.
  - Card 14 covers all of these.
- **Card 12, farmkit and `lymbin.BuildFarm`.**
  - Readers: `internal/testkit/enforcement_test.go:22-31,68` (kitDeniedImports includes `os/exec`); `pattern/PATTERN-test-isolation.md` (the lymbin exemption covers `go build` of `./cmd/lym` only); lymbin's package comment.
  - Card 12 covers only the lymbin comment (finding 1).
- **Cards 9 and 11, declared loop files.** They extend `unboundedWaitFiles` and `PATTERN-daemon-wakeups.md`, so these are covered.

**Findings**

1. **BLOCKING, consistency, card 12 (`12-lymfarm-main.md`).** farmkit's non-test file must import `os/exec`, since `Start` returns `*exec.Cmd` and spawns. But `internal/testkit/enforcement_test.go:22-31,68` denies `os/exec` to every kit except lymbin, tmuxkit and llmkit. `lymbin.BuildFarm` also widens the lymbin exemption, which `pattern/PATTERN-test-isolation.md` ("exempt … covers `go build` of `./cmd/lym`") scopes to `./cmd/lym`. No card targets `internal/testkit/enforcement_test.go` or `pattern/PATTERN-test-isolation.md`, so TestEnforcement_TestkitInvariant fails once card 12 lands.
2. **MEDIUM, consistency, card 5 (`05-gaterun-guards.md`, Tests paragraph).** TestRunTierProcessCap and TestRunTierMemoryGuard stay in gatecli. They build their expected lines and fixtures from symbols that card 5 moves into gaterun unexported:
   - `processCapLine` (tierrun_test.go:374);
   - `memoryGuardLine` and `testRunFlagPrefix` (tierrun_test.go:452,488);
   - test constants and helpers from the moved test files: `guardTree`, `guardLimit`, `guardFloor`, `guardTestDir`, `guardFilter` (memoryguard_test.go:20-30), and `testBinaryPath`, `testBinaryPID` (watchdog_test.go:23,26).

   The card rescripts the seams but names none of these, so gatecli's test build breaks. The card should say where the expected lines and constants come from: literals in gatecli's test, or an export.
3. **MEDIUM, consistency, card 5 (`05-gaterun-guards.md`, Intent and Tests).** Today the production memory guard prints each kill's line to stderr itself (memoryguard.go:287, `printLine(g.out, line)`). `runTierCommands` never prints guard lines (tierrun.go:188-199). With the new `MemoryGuard func(ctx, pid) []GuardKill` seam, TestRunTierMemoryGuard's assertion that the kill line is in stderr (tierrun_test.go:520) holds only if the scripted seam writes to stderr. The card does not say who writes the line under a scripted seam, so its claim that the rows "pin … the lines in causes, stderr and log" is unbacked.

**Tool calls**

- grep for the moved gatecli file paths across `.go`, `.md` and `.yaml`: the manifest held only the cmd/lym list and the PATTERN file, not docs or other references.
- grep gatecli for card 6's moved identifiers: the manifest lacked their test users outside the moved files.
- grep for gate key-list files, `RoleSlackRelay` users, status-envelope consumers and docs naming the gate verbs: these readers were absent from the manifest.
- grep `tools/deploy/main_test.go` for drift guards and docs naming deploy: the manifest held only the test file's header.
