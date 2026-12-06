```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens leaves 3 findings, all LOW: two documents still name `TestSmokeLifecycle`, which the diff split into `TestSmokeSessionReconcile` and `TestSmokeAttach`, and one test file's header describes coverage that moved to tier0. Nothing more serious turned up.

**Per change, the set I found, and whether it is covered:**

1. **`reedCLI.watchdogSinkDir` seam** (`internal/reedcli/cli.go:97`, `watchdog.go:831-835`).
   - Readers: the watchdog `RunE` (nil falls back to `logger.SetDurableSinkDir`, so production behaves as before) and `watchdog_integration_test.go:191`.
   - `armwindowchild.go:69,73` calls the logger directly and is not part of this seam.
   - `TestWatchdogCmd_FailsOnAnUnusableLockPath` takes the nil default and resets the sink in cleanup.
   - Covered.
2. **`logColdAddAttribution` extracted** (`internal/reedengine/strand.go:538-546`).
   - Its one caller is `AddStrandUnless` (`strand.go:591`); its test is `strandplan_test.go:96`.
   - The log text is the same, and the `ensuresession_integration_test.go` header now points to `strandplan_test.go`.
   - Covered.
3. **Debug-log smoke passes `LYM_REED_DEBUG` to the child only.**
   - The child reads it through `template_posix.yaml:5` (`${env:LYM_REED_DEBUG:-0}`) via `LoadConfig`.
   - `lymbin.RunWithEnv` adds the variable to the child's environment alone (`lymbin.go:163`).
   - Covered.
4. **`TestSmokeLifecycle` split** into `TestSmokeSessionReconcile` and `TestSmokeAttach` (the latter takes over `TestSmokeWarmPath`).
   - Referrers: `internal/reedcli/smoke_test.go:203` and `tools/sandbox/SANDBOX-REED-SUITE.md:325,363,364`.
   - Not covered: these lines still name the old test (findings 1 and 2).
   - The other referrers are measurement reports under `docs/research` and `docs/benchmarks`, which the rubric exempts.
5. **`TestSmokeStateRecovery` split** into `TestSmokeStaleStateFile` and `TestSmokeOrphanSession`; **`TestUnlessName`** became `runUnlessNameSteps`.
   - Only measurement reports refer to the old names. Covered.
6. **`TestSmokeSwitchDeclinesStencilSeedPass` moved from tier2 to tier1.**
   - The file uses `lymbin` and `hubforge` and no `tmuxkit` spawn (`smoke_switchseed_test.go:19-37`), so it meets the tier1 rule in `PATTERN-test-speed`. Covered.
7. **Files left without a test function**: `unlessname_integration_test.go` and `attachgeometry_integration_test.go` are now support files.
   - Their headers say so and neither calls `tiergate.Require`. Covered.
8. **Removed or renamed reedengine tests and helpers** (`compressedWatchdogTiming`, `newReapFixture`, `unusableHubPath`, `restartSession`, `countLogsWithPrefix`, `setupAttachGeometryFixture`, `bootWatchdogEngine` and others).
   - A search outside the diff finds no reference left. Covered.
9. **Cross-file "pinned by" comments** in `tmuxconf_test.go:84`, `window_test.go:3`, `windoworder_test.go:4`, `windoworderplan_test.go:4`, `ownwindow_test.go:175`, `lifecycleplan_test.go:3`, `spawn_test.go:3`, `bindings_test.go:4` and the `attachgeometry` header.
   - Each names a file that still holds the claimed check. Covered.
10. **`lifecycle_integration_test.go` header.**
    - Not covered: the diff moved Down's listing to `lifecycleplan_test.go`, but the untouched header still says the file proves "what Down lists" (finding 3).
11. **Research doc edits** (`docs/research/README.md:453`, the remeasure `report.md` preamble).
    - The status stays `open` and the index outcome opens with "open", as `PATTERN-research-preamble` requires. Neither file names the tooling. Covered.
12. **Commit messages and departures.**
    - The two commits in the range carry no `Pattern-Departure:` or `Loosened-Check:` trailer, and no PATTERN changes were declared, so nothing to check. Covered.

**Findings:**

1. **LOW, consistency** — `internal/reedcli/smoke_test.go:203`. The doc comment of `harnessShellBinaryPath` says it serves "the TestSmokeLifecycle harness session". The harness step now runs in `TestSmokeAttach` (`smoke_warmpath_test.go`, `AttachRendersInsideHarnessPane`). Evidence: `smoke_test.go:203`, and diff piece 006 (the `smoke_warmpath_test.go` hunk at old line 187).
2. **LOW, consistency** — `tools/sandbox/SANDBOX-REED-SUITE.md:325,363,364`. The suite doc names three `TestSmokeLifecycle` subtests that no longer exist:
   - `AttachRendersInsideHarnessPane` is now in `TestSmokeAttach`.
   - `UpWithOnlyForeignPanesKeepsSessionUsable` and `ForeignPaneIsReapedNotAdoptedByAdd` were merged into `TestSmokeSessionReconcile/ForeignPaneIsReapedByUpAndNeverAdoptedByAdd`.

   A reader of the M16 regression note is sent to tests that are gone. Evidence: `SANDBOX-REED-SUITE.md:325,363-364`, and diff piece 004 (`smoke_lifecycle_test.go`).
3. **LOW, consistency** — `internal/reedengine/lifecycle_integration_test.go:3`. The untouched header says the file proves "what Down lists and writes while it ends a session or a server". The diff moved the listing check (`TestDown_ListsEveryWindowsPanesOverACorruptState`) to `lifecycleplan_test.go`. The tier2 test that remains asserts only the server ending and the stop write. Evidence: `lifecycle_integration_test.go:1-5`, and diff piece 013 (the `lifecycle_integration_test.go` and `lifecycleplan_test.go` hunks).

I created no throwaway repository.

**Tool calls:**
1. Grep for renamed or removed test names across the repo, to find referrers outside the diff that my context did not hold.
2. Filtered that result to drop the measurement reports, because the first output was cut off.
3. Grep of `smoke_switchseed_test.go` imports, stale helper names and allowlists, to check the tier1 move and leftover references.
4. Read `SANDBOX-REED-SUITE.md` and `smoke_test.go` around the stale lines, plus a scan for cross-file test-file references, to quote the evidence.
5. Read the headers of `smoke_lifecycle_test.go` and `lifecycle_integration_test.go` and the scenario names in `smoke_test.go`, to confirm whether the headers match the moved tests.
