```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths, tracing every existing code path that writes or reads the state the record's decisions touch.

**Paths traced, per decision**

- **D1/D3, `cmd/lym/filelength_test.go` ratchet.** Breaks. It reads the line counts of `internal/creelengine/verbs.go` (1397) and `internal/boardcli/cli.go` (1444). It fails when a listed file shrinks without its entry being lowered, and when one grows at all. D3 moves rules out of `verbs.go`, so `verbs.go` must shrink or stay level. Lowering its entry means editing a `cmd/lym` file, which Scope does not list.
- **D1/D3, `cmd/lym/daemonwakeups_test.go` `unboundedWaitFiles` and `pattern/PATTERN-daemon-wakeups.md`.** Breaks. Both name the files that hold each wait loop and its backoff: `internal/creelengine/deliver.go`, `internal/slackengine/relay.go`, `internal/slackengine/holder.go` and `internal/slackengine/bridgepoll.go`. D3 moves the backoff, retry-cap and relay give-up rules into pure functions but does not say which file they land in. A duration rule moved to a file outside the list leaves the sub-second scan, and the background then names the wrong file. D9 covers test holders only.
- **D2, exported API and importers.** Survives, as far as the cited files show.
- **D3 and the skip bypass, read per call by the writers.** Breaks. `SetOwners` (`ownerset.go:179-187`) and `commitBoardWriteAndPush` (`registrysetter.go:173-180`) call `ApplySkipEnv` and branch to `CommitWritten` with no pull or push. `TestBoardWrites_UnderTheSkipVariables` (`statuspushed_integration_test.go:185`) proves those writer branches. Folding its cases into `skipenv_test.go` proves only the env fold. Also, `ApplySkipEnv` reads `os.Getenv` (`skipenv.go:13-20`), so it is not pure as D3 states.
- **D4/D5, `TestCreelCLI` on one copied hub with a daemon, socket and journal directory per step.** Breaks. `hubgeom.CreelGeometry(hubPath, tempRoot)` (`internal/hubgeom/creelgeom.go:20-37`) derives `SocketPath`, `StateDir`, `JournalDir`, `LockPath`, `DaemonLogPath` and `FlagDir` from the hub path alone. The verb path `hubClient` (`internal/creelcli/cli.go:205-222`) and the rig (`cli_test.go:361-386`) both derive the geometry this way. So every step on one hub resolves to the same socket, journal, daemon lock and flag dir. Today each subtest gets its own because `newRig` calls `hubforge.CopyHub` per subtest. `seam` is also a package global swapped per rig (`cli_test.go:377-383`). Separate geometry per step would need a new production seam, which conflicts with D2.
- **D5, cross-hub steps on "one hub".** Breaks. The cross-hub post and read step and the `hubs` step need a second hub. `addHub` (`cli_test.go:389-407`) makes it with another `CopyHub` and a rewritten shortname, so "copies one hub" cannot hold for those steps. The record does not say so.
- **D7, `scankit.callSites` package set.** Breaks for `internal/boardengine`. The counter sees only `internal/hubforge` and `internal/gitkit` (`buildercalls.go:19-22`). `internal/boardengine` tests also drive git through calls it does not count: `boardkit.InstallReplay` (20 sites) and the `fabricengine` calls `NewBolt`, `PushPairAnchored` and `ReconcileOrigin`. A new git step through those escapes the cap, so D7's bound ("a new hub step still raises the count") does not hold there.
- **D7, `RequireFloor(total, 1)`.** Survives for all four directories: each holds at least one `hubforge` call site (`boardtest` has one `CopyHub`).
- **D8, `package_costs` `latest`.** Survives. It is hub-wide and written by any host; the gate report shows `neve` and `septim` rows. A tier1 run whose `measured` time falls outside the run shows a stale row, so the tie D8 names reads right.
- **D9, other PATTERN holders in scope.** Survives under D9's general rule. `pattern/PATTERN-reed-panes.md` names `TestCreelStore_DeliverySeamImports` (`internal/creelengine/seam_enforcement_test.go:45`). `pattern/PATTERN-agent-addressing.md` names `TestPeerProcess_OtherNetNamespace`. `pattern/PATTERN-tent-exits.md` names two intake tests. D9's known-holders list is not exhaustive, but its rule covers every named holder.
- **D6, `cmd/lym/testonlycode_linux_test.go` allowlist.** Survives. `WriteHold` and `WriteSetup` stay used by other packages' tests.

**Findings**

1. **MEDIUM, design. `decision-record.md` D5 (`internal/creelcli`).** The single shared hub cannot give each step its own daemon, socket and journal directory as D5 promises: creel's geometry is a function of the hub path. Evidence: `internal/hubgeom/creelgeom.go:20-37`; `internal/creelcli/cli.go:205-222`; `internal/creelcli/cli_test.go:361-386`. The cross-hub steps also need a second `CopyHub` (`cli_test.go:389-407`).
2. **MEDIUM, scope. `decision-record.md` D3 and Scope.** Moving rules out of `internal/creelengine/verbs.go` forces an edit to the `cmd/lym/filelength_test.go` ratchet entry. Scope does not list it, and no decision names it. Evidence: `cmd/lym/filelength_test.go` ratchet entry at line 35 and the `lines < listed` case in `fileLengthFailures`.
3. **MEDIUM, design. `decision-record.md` D3 and D9 (slack and creel wait rules).** Moving the backoff, retry and relay wait rules out of the listed loop files takes them out of the `cmd/lym/daemonwakeups_test.go` sub-second scan. It also leaves `pattern/PATTERN-daemon-wakeups.md` naming the old files. The record says neither where the rules land nor that the list and background follow. Evidence: `cmd/lym/daemonwakeups_test.go:25` and lines 65-74; `pattern/PATTERN-daemon-wakeups.md:102-150`.
4. **MEDIUM, design. `decision-record.md` D3 (`internal/boardengine` skip bypass).** Folding the skip cases into `skipenv_test.go` drops the writers' skip branches that `TestBoardWrites_UnderTheSkipVariables` proves. `ApplySkipEnv` also reads the environment, so it is not pure. Evidence: `internal/boardengine/skipenv.go:13-20`; `ownerset.go:179-187`; `registrysetter.go:173-180`; `statuspushed_integration_test.go:185-211`.
5. **LOW, design. `decision-record.md` D7 (`internal/boardengine` bound).** The cap does not count `boardkit` or `fabricengine` git calls, so a new git step through them does not raise the count. Evidence: `internal/testkit/scankit/buildercalls.go:19-22`; usage counts gathered over `internal/boardengine/*_test.go`.

**Tool calls**

1. Grepped `internal/creelcli/cli_test.go`, `internal/creelengine/geometry.go` and `internal/creelcli/hubdirectory.go`: needed how each creelcli test step gets its socket and journal.
2. Read `cli_test.go:355-425`, `hubgeom.CreelGeometry` and the `seam` variable: needed the rig's geometry source and how the seam is swapped.
3. Read the `cmd/lym/daemonwakeups_test.go` header and list, and `pattern/PATTERN-daemon-wakeups.md:95-155`: needed the guard's file scope, which my context lacked.
4. Read the `PATTERN-sole-parsers` and `PATTERN-reed-panes` lines naming in-scope packages, and grepped the test-only allowlist: needed the other backgrounds and allowlists that cite in-scope code.
5. Located `TestCreelStore_DeliverySeamImports`: needed whether the holder `PATTERN-reed-panes` names exists in scope.

I created no throwaway repository.
