```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I checked whether each planned row reaches its branch, would fail if the code broke, and is needed. I made 6 extra tool calls.

**Findings**

1. MEDIUM — Card 6 (drift-capture-compare-flows), D4. `TestCaptureCurrent`'s cases cannot become rows of `TestRunCapture`.
   - `TestCaptureCurrent` drives a different entry point, `CaptureCurrent`, not `RunCapture`. Its cases are concurrent captures writing their own directories, a lock wait that doubles from one second, a capture inside a gate's slot, and the failing-command table (exploration §5).
   - `pattern/PATTERN-daemon-wakeups.md:49` lists the current capture's lock wait in `internal/driftengine/capture.go`.
   - A `TestRunCapture` row cannot reach these branches unless it calls `CaptureCurrent`. The card deletes `TestCaptureCurrent` without saying so.
   - The card also lists "one held briefly is waited for" as a capture row, but that case is `TestCaptureCurrent`'s.
   - Fix: state that these rows call `CaptureCurrent`, or keep `TestCaptureCurrent` as the current-capture flow.

2. MEDIUM — Card 3 (drift-step-rules), D5. The new `TestCheckDirs` rows cannot fail when the code is wrong, and they re-check a lower package's rule.
   - `internal/driftengine/config.go:317-339`: `CheckDirs` returns only nil or a `refuseKey` error.
   - A "no dir runs in the anchor" row cannot observe where the dir resolved. An absolute-dir row and a joined-relative-dir row only re-check `gateslot.ResolveCommandDir`.
   - The card itself calls that resolution a lower package's rule (D5), and D5 deletes such re-checks.
   - `TestCheckDirs` already holds `AnExistingDirUnderTheWorktreeRootPasses` and `ADirMissingUnderTheWorktreeRootIsRefused`.
   - Fix: drop the planned rows. The dir cases from card 6 go, or keep one wiring row there.

3. MEDIUM — Card 10 (farm-provision-rule). Merging the bad-version, unknown-language and unkeepable-distribution rows into one stream-error row drops the only `tier0` coverage of those checks.
   - The checks live in `connection.openToolchainStream`, which `provisionStartRefusal` does not decide; it only receives the stream's error.
   - A grep for `openToolchainStream`, `VersionIsNoRelease` and `IsNoRelease` across `lymnet/farmserve/*_test.go` matched only `connection_test.go`, `export_test.go` and `findtoolchain_test.go`.
   - `connection_test.go` holds `TestBeginProvisionRefusesWhatItCannotMeet`, whose rows include `AGoVersionThatIsNoRelease`, `ADotnetVersionThatIsNoRelease` and `ALanguageTheFarmDoesNotRun`.
   - Fix: keep the version and language rows as connection rows.

4. MEDIUM — Card 11 (farm-root-rules). The premise for folding `FreeSpaceShortAfterATrimAnswersBusy` and `AnUnreadableRootRefuses` is false.
   - The card says each subtest's only assertion is one of the rule's answers. In fact both also assert `root.trims` (1 and 0) and an empty `s.report("")` holder and hold (`lymnet/farmserve/scheduler_test.go:226-249`).
   - That is the trim-before-busy order, which `weighRoot` and `busyAfterTrim` do not hold.
   - The planned `weighFacts` subtable repeats branches that `TestScheduler` already reaches over `fakeRoot` in `tier0` (`scheduler.go:453-492`): drain, trim hold, unreadable root, grant, `trim:` hold and busy.
   - Fix: keep the two subtests as wiring rows. Limit the new rows to what `TestScheduler` does not reach, such as the own-user busy way forward.

5. LOW — Card 23 (orchcli-rules), test economy. `noticeForHub` is a comparison of two cleaned paths (`pushnotifier.go:36`, `reconcilenotifier.go:34`).
   - Its rows ("the same and another hub") check only string equality.
   - Card 25's push-notifier flow already keeps "a notice of another hub is not posted".
   - The row repeats that case. The function's rows should be cut to the `drivableEntry` rows.

6. LOW — Card 24 (orchcli-start-flow). The refusal row cannot be run through `startHarness.run` as the card says.
   - Asserting that the owner archive ran needs `h.cli.readBeamFacts` stubbed and `startHarness.runWith` called with `BeamUpOptions{ArchiveOwned: …}` (`internal/orchcli/start_test.go:1206-1215`).
   - The card's Uses list lacks `internal/orchcli#startHarness.runWith`.

7. LOW — Card 13 (farm-serve-flow). The row mechanics are unclear, and the new test repeats an existing one.
   - The card says each row runs the server through `Run` over the pipe dial. Yet its Uses lists `callerPair`, `connectionOn` and `updaterIn`, which drive a connection and updater directly, and omits `pipeDial`, `caller`, `awaitHello` and `options`.
   - It cites "the rig's fixed clock", which no listed helper provides.
   - The existing `TestRun` already drives `Run` over `pipeDial` (`serve_test.go`), and card 16 deletes it.
   - Widening `TestRun` into the flow would add no new top-level test. D5 frees the name, since `pattern/PATTERN-run-fsm.md`'s `TestRun` is `internal/runpusher`'s.

8. LOW — Card 20 (orch-restart-flow). The usage-limit switch row comes from `TestWatcher_UsageLimitSwitchRestartsTheOrch`, which uses `restartEnv.stopOnLimit` (exploration §2, `restart_test.go`).
   - The card's Uses names `watchEnv.stoppedAtUsageLimit`, the `limitedWatchEnv` option of `watcher_usagelimit_test.go`, and omits `stopOnLimit`.

9. LOW — Card 5 (drift-producer-flows), D4. `TestJudgementGate` is labelled the judge producer's flow, but it tests only the judgement-file gate (`judge_test.go`).
   - The exploration names Drift-Verify as the judge row. `TestDriftVerify` (card 4) is the judge producer's existing test.

10. LOW — Card 3, D2's no-change-of-behaviour bound. `nextFreeBackup` moves from one `os.Lstat` per candidate to one `os.ReadDir` of the parent.
    - Today an Lstat error other than not-exist counts as taken (`capture.go:262-276`).
    - With a parent that is searchable but not readable, `ReadDir` lists no names and returns `.1` even when `.1` exists. The card does not cover that case.

**Extra tool calls**
- Imports and package clauses of `serve_test.go`, `listenersocket_integration_linux_test.go`, `listenerdial_linux_test.go`, `ramroot_integration_linux_test.go` and `sshd_integration_linux_test.go`, to check cards 8 and 14's package switches for import cycles. None found.
- `modes.go` (`runServeMode`, `runProbeMode`), `modesownuser.go:70-92` and `connection.go:222-300`, to check card 12's and card 9's facts against the code. They match.
- `orchcli/watch.go` (`ownHoldCovers`), `TestStart_ArchivesBeforeRefusingAForeignOwner` and the `readBeamFacts` wiring, for cards 23 and 24.
- `orchcli/pushnotifier.go`, `reconcilenotifier.go`, and `scheduler.go:450-505` with `scheduler_test.go:226-249`, for cards 23 and 11.
- A grep for `openToolchainStream` and its version-check tests, plus the shape of `TestRun` in `serve_test.go`, for cards 10 and 13.
