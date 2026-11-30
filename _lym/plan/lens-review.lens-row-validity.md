```yaml
lens: row-validity
outcome: reported
```

Row-validity review of the 18-card farm-core plan.

1. **MEDIUM — Card 5, deleted tests leave `runTierCommands` untested.** Card 5 deletes `internal/gatecli#TestRunTierProcessCap` and `internal/gatecli#TestRunTierMemoryGuard`. Those tests asserted the tier-result mapping, which stays in `gatecli#runTierCommands`:
   - exit 1 for a command that exited 0 under a tripped cap (`tierrun_test.go:376`) or after a guard kill (`:518`);
   - `processCapped` and `memoryStopped` (`:366`, `:509`);
   - the `slicePressure` and `stoppedOnSlicePressure` rerun decision (`:524`);
   - the unfinished-tests line naming `TestHog` from the counter (`:529`);
   - the cap and guard lines in causes, stderr and log (`:379`, `:521`).

   `TestRunCommand` in `gaterun` sees only `Stops`, and the counter stays in `gatecli`. The card says `TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap` covers this. That test covers only the scope memory cap, so the process-cap and guard-kill mappings, slice-pressure and the unfinished-tests line lose every test. Fix: keep both `runTier` tests in `gatecli` (with seams exposed through `testRequest` or `Guards`), or move their result-mapping rows to a `gatecli` test.

2. **BLOCKING — Card 15, bind-cause row cannot reach its branch.** The last row of `TestFarmListenAuthenticatesTheFarm` starts "a second listener on the held port" in the same hub and expects a status cause naming `lym gate farm pair`. Card 13's `Run` takes the listener lock before it binds, so a second listener in that hub returns `ErrRunning` and never writes a bind cause. The row fails as written. To reach the bind cause, the port must be held by something other than this hub's listener, such as a plain `net.Listen` in the test or a listener of another hub's paths.

3. **MEDIUM — Card 11, `TestRun` relies on a pid the lock does not record.** The lock row asserts that `ErrRunning` names "the holder's pid, which the lock file records". `internal/lock` writes no pid: `ls internal/lock` shows `lock.go` and `tracked.go`, and neither calls `Getpid`. The board server keeps its pid in its own log and state files (`internal/boardserve/run.go`). The card names no pid record or `Options` field, so nothing the card prescribes produces the pid the row asserts. Fix: name the pid file the server writes after taking the lock, or drop the pid from the row.

4. **MEDIUM — Card 7, tier0 test spawns git.** `TestRunGreenAwareRunsTheAttemptThroughTheExecutor` is tier0, yet it uses `internal/gatecli#newStrayRepo`, which runs `gitkit.Git` init and commit (`strayfiles_integration_test.go:30-31`). `runGreenAware` also calls `untrackedBeforeRun`, which runs `git ls-files` for a run with invocations. That breaks PATTERN-test-speed's "tier0 spawns nothing". Fix: make the test tier1, or drive a run with no invocations over a plain `t.TempDir` and drop `newStrayRepo` from Uses.

5. **MEDIUM — Card 15, two acceptance rows need wire access nothing provides.**
   - The reflected-challenge row "drives with `farmwire`" a client that reflects the listener's challenge and proof. `farmwire`'s exported surface (`Handshake`, `Conn`) has no way to send a chosen challenge or proof, and `Handshake` takes a token, which a reflecting client lacks.
   - The flipped-MAC row needs a byte-corrupting `net.Conn` wrapper under `Handshake`.

   Neither helper is listed on card 15 or provided by card 9. As written the D5 reflected-challenge acceptance row cannot be built. Fix: add a raw-frame test helper (for example in `farmwire` test support or a testkit) and list it.

6. **LOW — Card 3, machine-file rows land in the wrong table shape.** `internal/gateslot#TestLoadConfig`'s main table holds one hub `contents` string and no machine file (`config_test.go:265-270`). Machine files are only in the `machineTests` sub-table (`config_test.go:451-466`), whose rows check errors through `wantErr`, `wantContains` and `wantMissing` and have no `want Config`. The row "a machine file setting `farm.listen: 0.0.0.0:41234` (decoded)" therefore needs a field the table lacks. The card should say which table and add the decoded-value check.

7. **LOW — Card 15, "both logs" is unspecified.** The wrong-token row asserts that "both logs name the failed proof without the token". No card says where `lym gate farm listen` or `lymfarm serve` writes its log when the test starts them directly: no stderr redirect to `FarmListenerLogName` and no log file for the server. The assertion has no defined source.

8. **LOW — Card 10, refusal row repeats existing coverage.** `TestResolveFarmBinary`'s `ErrTestBinary` row repeats behaviour `internal/selfexec#TestResolveLymBinary` and `#TestLymBinary_RefusesTheRunningTestBinary` already reach, since `ResolveFarmBinary` delegates to `ResolveLymBinary`. Only the beside-lym path row is new; it could be a row of `TestResolveLymBinary`'s table.

9. **LOW — Card 11, backoff row never returns on its own.** The `TestRun` backoff row expects waits of 1 s, 2 s and 4 s up to 30 s through an injected `After`. `Run` loops until its context ends, so the row must cancel from inside the `After` seam after the 30 s cap. The card doesn't state that stop condition. Without it the row hangs, or never shows that the waits stay at 30 s.

Tool calls made:
- Read the stray-file test headers and tiers, `newStrayRepo`, the `TestLoadConfig` and `seedGateConfig` locations, `internal/lock`'s pid handling, `selfexec`'s tests and the runproc subject-end test. My context had only the gatecli inventory summary, not these bodies.
- Read `TestLoadConfig`'s table shape and machine-file sub-table, plus the `internal/lock` file list. My context lacked the table structure and whether the lock records a pid.
