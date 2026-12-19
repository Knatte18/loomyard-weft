```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the existing code paths that read or reset what each decision changes, to find where the record's result does not survive.

**Paths traced, per decision**

- D2, new production files and the file-length guard (`cmd/lym/filelength_test.go` ratchet): survives, because D8 lowers or removes the ratchet entry.
- D2, new production files and the wait-loop list (`cmd/lym/daemonwakeups_test.go`): survives, because D2's bound keeps every loop in its listed file.
- D2, moved functions and the dead-code guard (PATTERN-test-only-code): survives, because the moved functions are called by production.
- D2, `internal/orchengine` moves and the watcher's persisted `State` on restart and resume: survives. The decision values are computed, never stored, so a restarted watcher reads the same `State` fields.
- D2 and `internal/beamcli/dobbydeps.go`'s deps seam, which the peer run `test-cut-dobby-batten` relies on: survives within D2's bound that no deps field is assigned.
- D3, the farmserve rig in `lymnet/farmserve/starthost_test.go`, and `TestMain`'s `farmstart.ServeRole(serveFarmMode)` on a build of another OS: **breaks** (F1).
- D3 and the tier0 purity scan (`impactset.FileTier`): survives. Rig files hold no test function, so they name no tier and are not scanned.
- D5/D6, folded tests carrying `//testtiming:keep`, and the keep reader `internal/testcover/keep.go` `ScanKeeps` with the stacked-keep rule: **breaks** (F2).
- D6, `TestCLITree_EveryCommand`'s `t.Chdir`, folded into one table beside parallel wiring tests: **breaks** (F3).
- D6, `TestFileLength_FailuresNameTheFix` as a row of a guard that carries `//lym:only darn-guards finalize`, read by the gate's guard step: **breaks** (F4).
- D6, every other `//lym:guard` or `//lym:only` test, read by the guard step by name: survives, since names and markers stay.
- D7, the `latest` cost in `lym gate report`'s `package_costs`, which is the newest kept record per package and tier (`internal/gatecli/report.go:330-331`): survives only when the cost is read straight after the whole-package call. A later narrowed card-gate run of the same tier replaces `latest` with a partial cost. D7's "right after" wording covers this; noted, not raised.
- D7, `calls` as proof that each package ran: **breaks** (F5).
- D8, guard allowlists keyed on test files of the six packages: survives. The only such keys in `cmd/lym` name `cmd/lym`'s own guard files, which D6 keeps, plus the synthetic `lymnet/farmserve/a_test.go`.

**Findings**

F1
- Severity: MEDIUM
- Class: design
- Location: `_lym/discussion/decision-record.md`, D3, `lymnet/farmserve` bullet
- Summary: D3 moves the connect-and-lease helpers into a file that only Unix builds compile, so the tier0 tests that use them stop building on Windows. `lymnet/farmserve/starthost_test.go` carries `//go:build unix`, and `starthost_other_test.go` (`//go:build !unix`) holds only a `serveFarmMode` stub. The tier0 files `serve_test.go`, `connection_test.go` and `update_test.go`, which declare those helpers today (`pipeDial`, `callerPair`, `awaited`), have no build constraint. No gate catches this: `cmd/lym/crosscompile_test.go` builds only for `GOOS=linux`, and builds no test binaries. Moving the run-lease and polling helpers out of the `_linux` files also widens them to every Unix.
- Evidence: `lymnet/farmserve/starthost_test.go:1`, `lymnet/farmserve/starthost_other_test.go:8`, `lymnet/farmserve/serve_test.go:69`, `lymnet/farmserve/connection_test.go:76`, `cmd/lym/crosscompile_test.go:2,66`
- Fix: name a rig support file with no build constraint for the helpers every OS's tests use. Keep OS-bound helpers in a file with the matching OS suffix.

F2
- Severity: MEDIUM
- Class: design
- Location: `_lym/discussion/decision-record.md`, D5's `//testtiming:keep` sentence and D6's wiring-fold bullet
- Summary: D6's fold target can carry only one keep marker, but D5 says each folded test's marker goes with it. The fold takes in seven keep-marked tests: `TestRootHookSuppressedUnderTest`, the three `TestExitCode_*` tests, `TestJSONHelp_Schema`, `TestShortcuts_FileAndRootListing` and `TestPersistentPreRunE_NoInfoOrWarnLoggingAheadOfSeedStencils`. `ScanKeeps` maps one reason to each top-level test, and `pattern/PATTERN-test-speed.md` says "Two stacked keeps stay an error". The fold therefore either errors the keep scan or drops six reasons, and the redundancy report's "Kept" list loses them.
- Evidence: `cmd/lym/main_test.go:62`, `cmd/lym/exitcode_test.go:45,91,133`, `cmd/lym/jsonhelp_test.go:75`, `cmd/lym/shortcuts_test.go:63`, `cmd/lym/prerunlogging_test.go:40`, `internal/testcover/keep.go:22-45`, `pattern/PATTERN-test-speed.md:185`
- Fix: state how a fold treats keep markers. Either the table carries one keep line whose reason names what each row pins, or a keep-marked test that pins what no row reaches stays apart.

F3
- Severity: MEDIUM
- Class: design
- Location: `_lym/discussion/decision-record.md`, D6's wiring-fold bullet
- Summary: D6 folds `TestCLITree_EveryCommand` into one table with the parallel wiring tests, which Go's `t.Chdir` does not allow. The test calls `t.Chdir(t.TempDir())`, and its doc says "It chdirs, which is process-global state, so neither it nor its subtests run in parallel". Go's `t.Chdir` cannot run in a parallel test or one with parallel ancestors, while the wiring tests it would join call `t.Parallel`. Either the whole table goes serial, or the chdir row panics or races the other rows' working directory. The record does not say which.
- Evidence: `cmd/lym/clitree_test.go:101-105`, `cmd/lym/filelength_test.go:107,125`, `pattern/PATTERN-test-speed.md:290-291`
- Fix: keep the chdir walk as its own serial test, or have D6 state that the folded table is serial and names the process-global state.

F4
- Severity: MEDIUM
- Class: design
- Location: `_lym/discussion/decision-record.md`, D6's failure-message bullet
- Summary: D6's own example would move the ratchet rule's only test out of the task gates. Making `TestFileLength_FailuresNameTheFix` "a row of its guard's self-test" puts it under `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which carries `//lym:guard` and `//lym:only darn-guards finalize`. The guard step skips that test at every other key. The unmarked test is the only one of `fileLengthFailures`, the cap and ratchet rule, and it runs at every task gate today. D6's same-markers rule covers only a marked test folding into another, so it does not stop this. No separate self-test of the file-length guard exists for the row to join.
- Evidence: `cmd/lym/filelength_test.go:102-104,122-150`, `pattern/PATTERN-test-speed.md:198-203`
- Fix: state that an unmarked test folds only into an unmarked one, so its cases keep their gate keys, and keep `TestFileLength_FailuresNameTheFix` as the rule's table.

F5
- Severity: MEDIUM
- Class: design
- Location: `_lym/discussion/decision-record.md`, D7, and the `Review: D7` acceptance criterion
- Summary: D7 says each call's test counts in `calls` show that the tier ran each package, but `calls` holds only per-call totals. A call's `callCounts` has the slug, label, start and discovered, passed, failed and skipped totals, with no package. A call that skipped one of the six packages shows the same kind of totals.
- Evidence: `internal/gatecli/report.go`, the `callCounts` struct; `lym gate report --help`: "calls gives each gate call's test counts"
- Fix: take the proof from each package's `tier: 1` `latest.measured` time, which must fall after the measuring call's start. For `internal/orchengine` and `lymnet/farmserve`, state that they have no such row.

**Tool calls**

1. `internal/gatecli/report.go`, the code that builds `latest`: to see whether `latest` is the newest kept record. My context held only the row types.
2. Grep of `internal/` for the keep-marker reader, and of `cmd/lym` tests for list keys naming the six packages' test files: to trace the keep and allowlist readers, which the manifest lacked.
3. `internal/testcover/keep.go` `ScanKeeps`: to confirm one reason per test and the placement error.

I created no throwaway repositories.
