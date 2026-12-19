```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every bound, guarantee and claim about existing code that the record states.

**Claims attacked:**

1. D2 staging: the reads keep their branch and order on the Bouncer settle path (`LiveRed` on the auto-accept branch reused by the `state` closure, `escalateRecording`'s `OnHalt` then `state()` then the `atHardCap` file read, `softCapRule`'s previous-round reads, `retireContinue` then escalate). **Held.** The general rule covers every read, including the `grantedHardCap` read the list does not name.
2. D2 bound on guards that watch a source file by name: `daemonwakeups_test.go` lists `drive.go`, and `verifiedtree_test.go` watches `loomshed/redfirstgate.go` and `verifygate.go` by name. **Held**, because a moved rule makes no verify-tree call.
3. D2 ratchet: entries are lowered, or removed within the cap, "as that test demands". **Held** (`cmd/lym/filelength_test.go:81-90`; entries `bouncer.go` 2272 and `drive.go` 1035 at lines 48-49).
4. D2 `sheddriver` bullet: the repair-count and last-re-step fact functions decide the wake-stamp cases. **Broken**, finding 2.
5. D4 `sheddriver`: one nil row per optional closure on `Deps`, each pinning the stop meeting the later rows unchanged. **Broken for `Wait`**, finding 1.
6. D4 `loomshed`: a kept plan gate flow keeps the tree-sitter guard's allowed-list entry true. **Held.** The guard is per test binary and fails an entry that no longer links (`cmd/lym/treesitterlink_integration_test.go:27,36`).
7. D4/D5: three takeover tests kept in `shedengine`, with two folded in as rows. **Held.** All five are `tier1` in `takeoverrun_integration_test.go`. `TestRun_ExternalWriteSurvivesPersist` and `TestRun_CommitStatusRunsOutsideTheStateWriteLock` are `tier0`.
8. D5's kept test names (failed-write linux tests, `TestLoopIntegration_ArmingRefusalStopsAsBootstrap`, `TestVerifyGate_*`): **held**, all exist. The linux tests are `tier1`, so `shedadapters` and `sheddriver` keep a `tier1` test and D6's 0-after clause does not misfire.
9. D7 pins: `measured` is the tier run record's start, a cached package stays unmeasured, `ratchet.go` writes costs only for measured packages, and a carried record holds no costs. **Held** (`report.go:328-331`, `counters.go:385`, `ratchet.go:224-233`, `run.go:745`).
10. D7 fallback: before figures come from the unchanged packages. **Broken**, finding 3.

**Findings**

1. **BLOCKING, design**
   - Location: `_lym/discussion/decision-record.md:112-115` (D4 `sheddriver` bullet, changed by the F3 fix) and the D4 criterion at line 234.
   - Summary: The bullet asks for one nil row per optional closure on `Deps`, each "pinning the stop meeting the later rows unchanged, as `PATTERN-shed-driver` states". That pattern excepts `Wait`: a nil `Wait` removes no row and the driver waits on the real clock.
   - Counterexample: a nil-`Wait` row on a network-failure stop calls `time.NewTimer(delay)` (`internal/sheddriver/drivewait.go:112-115`) with a delay starting at 15 seconds. A `tier0` test then waits out a production duration, which breaks `PATTERN-test-speed`. A nil-`Wait` row on any other stop pins nothing.
   - Evidence: `pattern/PATTERN-shed-driver.md` ("A nil group or closure, `Wait` excepted… A nil `Wait` removes no row: the driver waits on the real clock"); `Deps.Wait` in `internal/sheddriver/drive.go`.
   - Fix: say "`Wait` excepted, as `PATTERN-shed-driver` states" in D4 and in its criterion.
2. **MEDIUM, design**
   - Location: `_lym/discussion/decision-record.md:70-71` (D2 `sheddriver` bullet).
   - Summary: The bullet says the functions computing the repair count and the last re-step decide the wake-stamp cases. They do not.
   - Counterexample: the wake-restart decision is inline in `drive.go`. It reads the `CompletedWake` seam only when the repair count is above 0, then compares `stamp.Sub(last) >= wakeRestartGap` and resets the count (`internal/sheddriver/drive.go:780-786`). `repairCount` and `lastRestepAt` (`internal/sheddriver/driverules.go:271-292`) only count and date records.
   - Consequence: the `TestGoDriver_Settle` wake rows (`drive_test.go:408-443`: eleven minutes, five minutes, a failing wake read, a stamp older than the new record) have no existing pure function to become rows of. The fix needs either a D2 staged move out of `drive.go`, where the seam is read on one branch only, or an explicit place in D4's flow.
3. **LOW, design**
   - Location: `_lym/discussion/decision-record.md:176-178` (D7 fallback).
   - Summary: The fallback row is the newest `tier1` row of `lym gate report` without `--slug`. That row may come from another slug's worktree, whose packages differ from the merge base, which breaks D7's claim that before figures are "measured on the unchanged packages".
   - `package_costs` keeps one newest row per package and tier across every kept record (`internal/gatecli/report.go:328-331`), so the row's source tree is unknown.
   - A sure fix exists: `lym gate test --help` offers `--no-carry`, and `-- -count=1` defeats the Go test cache. Prescribing those on the before call makes it measure every package and removes the need for the fallback.

No throwaway repository created.

**Tool calls:**
1. `Deps` struct in `internal/sheddriver/drive.go`, the wake/repair-count lines and the `Wait` fallback: needed to test D4's nil-closure claim and D2's wake claim.
2. Where each named test lives and its tier, and the tier of the linux tests: needed to test D4's and D5's name and tier claims and D6's 0-after clause.
3. `cmd/lym` guards naming the six packages' files, and the tree-sitter guard's rule: needed to test D2's watched-file bound and D4's tree-sitter claim.
4. `internal/gatecli/run.go` for carried and reused records' costs, and `lym gate test --help`: needed to test D7's carried-record pin and look for a no-cache option.
5. Where `wakeRestartGap` is defined, the `verifiedtree_test.go` watch list, and `filelength_test.go`'s failure messages: needed for D2's bound and ratchet claims.
