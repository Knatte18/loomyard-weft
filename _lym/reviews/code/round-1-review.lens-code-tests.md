```yaml
lens: code-tests
outcome: reported
```

Task: for each behaviour the diff adds or changes, name the test row that would fail if it broke (lens `code-tests`).

**Behaviour → pinning test**

- `buildvcs` stamp read and flags → `TestIdentityOf`, `TestStampFlags`, `TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity`
- Frame types, message field names, run writer, `Unregister` → `TestDecodePairing`, `TestRunWriter`, `TestMux`
- Tar stream, exclude patterns, `InitEmpty` → `TestWorktreeTarAndExcludePatterns`, `TestInitEmpty` (merge-conflict duplicates and a relative `core.excludesFile`: none)
- Exclude patterns carried from caller to the farm tree → none (F1)
- `RunAttempt` order, stop on failure, timeout, crash code, stray, refusals, build flags → `TestRunAttempt`. Caller cancel, context end between commands, guard stop → none (F9)
- RAM root reuse, remount, sweep → `TestServerReusesItsRAMRoot`; refusal with no root → `TestScheduler/AnUnreadableRootRefuses`
- Runner env, shared cache, process cap, closed input, no go, bad request, close-on-exec → `TestRunnerMode`
- Runner applies the sent watchdog and memory-guard settings → none (F2)
- Scheduler order, clamp, busy, cancel, report → `TestScheduler`
- Unpack refusals → `TestRunSession/RefusedTree_*`. Positive symlink and executable-bit unpack → none (F8)
- Run session cancel, timeout, overdue kill, crash kill, low space, cleanup, non-blocking `Serve` → `TestRunSession`. Spool write failure, oversized result, bounded result read against an escaped holder → none (F9)
- Server cancels a caller's runs and queued requests on a lost connection → none (F3)
- One farm, `Refused`, queue in record → `TestRun`; relay overflow, lost-while-leasing, cancel, start failure, protocol mismatch → `TestRunRelay`
- Unix socket lease, run, release, stale file, long path, drain, `ActiveRuns` → `TestSocket`. Drain wake by file event → none (F9)
- Drain causes → `TestListenerDrainCause`; wiring → `TestFarmListenerStartsOnceAndDrains` (`gate.farm.enabled` only)
- Single listener start → `TestFarmListenerStartsOnceAndDrains`; replacing an idle listener → `TestFarmPair`
- Replacing a listener with active runs waits for its drain → none (F4)
- `FarmLease` refusals and ctx cancel → `TestSocket`; a failing `tree` through the real `FarmLease.Run` → none (F6)
- `Host`, `TransferSec`, report split, `no_verdict_runs` → `TestWriteRunRecord`, `TestGateReport`
- Status `farm` object → `TestFarmStatusReadsALiveListenerByItsLock`; held host → `TestFarmStatusShowsHostsAndDownReason`; a wait's recorded host in status → none (F10)
- Request rendering and path rewrite → `TestFarmRunRequest`
- Farm attempt verdict mapping → `TestRunFarmAttempt`. Process-cap and memory-cap lines, call cancelled mid-attempt, lease error after the tree was sent → none (F5)
- Stay-local cases → `TestFarmRunStaysLocal` (`vstest`: none, F9)
- Fallback and one local rerun → `TestRunFarmFallsBackAndRerunsLocally`; second shortage or second pressure stop on the rerun → none (F9)
- Slot count and priority in the lease request; green record, phase and `Started` hooks on the farm path → none (F7)

**Findings**

- **F1 — MEDIUM, design.** `internal/gatecli/farmattempt.go` (`runFarmAttempt`) and `internal/farmserve/runsession.go` (`layOutTree`): no test fails if the caller's `info/exclude` or `core.excludesFile` patterns are dropped on the way to the farm (D10). Evidence: `farmattempt_test.go` `scriptedTree.Excludes` returns nil, nil, nil; no farmrun or runsession test sets or asserts a pattern; `gitrepo` tests cover only the two ends separately.
- **F2 — MEDIUM, design.** `internal/farmserve/runner.go` (`runRequest`, the `gaterun.Guards` literal): the mapping of the sent `BusyQuitSeconds`, `Watching`, `MemoryQuitBytes` and `MemoryGuarding` into the runner's guards has no test, so the farm could run unguarded (D12). Evidence: `runner_integration_linux_test.go` sets only `SamplePeriod` (process cap row); `TestFarmRunRequest` asserts none of these but `Watching == false`.
- **F3 — MEDIUM, design.** `internal/farmserve/connection.go` (`serveRuns`, the cancel loop after `Serve` returns): no test fails if a lost connection leaves runs, queued requests, slots or run directories behind (D12, D14). Evidence: `TestRunSession` has no lost-connection row (`connectCaller`'s cleanup asserts nothing); `TestFarmRunCutMidRunRerunsLocally` kills the whole farm process group, so the server's own cleanup never runs.
- **F4 — MEDIUM, design.** `internal/gatecli/pair.go` (`startFarmListener`'s `ActiveRuns > 0` branch, `awaitListenerDrain`): nothing pins that a pair never cuts a run in flight (D4, card 12). Evidence: no `_test.go` names `awaitListenerDrain`'s message or sets a replacement under an active run; `TestFarmPair` (`pair_integration_linux_test.go`) replaces idle listeners only.
- **F5 — MEDIUM, design.** `internal/gatecli/farmattempt.go` (`runFarmAttempt`): three outcomes are unpinned: the result's `ProcessCap` and `MemoryCap` mapped into `Stops` (D12); `ctx.Err() != nil` giving "the call was cancelled" and no rerun; and `lease.Run`'s error after the tree was sent, which the code returns as `fallback`. Evidence: `TestRunFarmAttempt`'s rows set neither cap field, cancel no context, and make `Run` error only before or inside the tree write.
- **F6 — LOW, design.** `internal/gateslot/farmlease.go` (`Run`): the rule that an error from `tree` closes the socket and is returned as it is has no test against the real client; losing the `l.close()` would hang a real call. Evidence: `socket_test.go` has no failing-tree row; the caller tests use the fake `scriptedLease`.
- **F7 — MEDIUM, design.** `internal/gatecli/farmroute.go` (`acquireFarm`, `runFarm`) and `run.go` (`runGreenAware`): no test pins the tier's slot count and the call's priority in the lease request (D14), a farm pass being written to the green record (decision record Constraints), or the phase and `observer.Started` hooks (card 12). Evidence: `farmroute_test.go` `scriptedLeaser.Request` ignores its request, and the `execution` there has a nil `green`, `phase` and `observer`; the farmrun integration tests assert no carry.
- **F8 — LOW, design.** `internal/farmserve/unpack.go` (`writeEntry`): no test fails if a legitimate symlink is not created or an executable file loses its bit on the farm (D10). Evidence: `TestRunSession`'s tar rows are refusals or an empty tar, and `tarOf` forces mode 0644; the farmrun fixtures hold plain files.
- **F9 — LOW, design.** Smaller untested paths, one finding: `gaterun/attempt.go` caller cancel and stop between commands or on a guard stop; `farmserve/spool.go` append failure; `connection.go` oversized result; `runsession.go` read deadline against a process holding the result pipe; `farmlisten/drain.go` `watchDrainFiles` wake; `farmroute.go` `farmRoute` with a `vstest` counter (D16 names it; `TestFarmRunStaysLocal` has no row); `rerunAfterFarm`'s second shortage and `pressureStop` marks (card 12). Evidence: the rows of `TestRunAttempt`, `TestRunSession`, `TestSocket` (`DrainAfter` fires at once, no `DrainFiles`), `TestFarmRunStaysLocal` and `TestRunFarmFallsBackAndRerunsLocally`.
- **F10 — LOW, design.** `internal/gatecli/status.go` (`runStatus`, the waits' host): the test cannot tell the recorded farm host from the local fallback, since farm and caller are the same machine name, so dropping `wait.Host` passes (D18). Similarly `listedAfterFarm = lease.ran` in `farmroute_test.go` does not check that the rerun's listing is taken with the local slot held (D17). Evidence: `farmrun_integration_linux_test.go` `TestFarmStatusShowsHostsAndDownReason` asserts `status.Waits[0].Host != rig.machine`; `farmroute_test.go` `listUntracked` fake.

**Tool calls**

1. grep of tests for listener start/drain-wait names, `ErrRunning` message, `cmd/lymfarm` tests: the manifest held only the diff's tests.
2. grep of `serve_test.go` and `farm_integration_linux_test.go` rows: existing farm tests were not in context.
3. read of `farm_integration_linux_test.go` and `serve_test.go` spans and grep for pair tests: to find existing coverage of replacement and token change.
4. read of `TestFarmPair`: to see whether any row replaces a listener with an active run.
