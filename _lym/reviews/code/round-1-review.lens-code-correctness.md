```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

**Per function or branch: the case I ran, and whether it is correct**

- `TestFarmFlowsOnOneLiveFarm`, when pairing fails: `pair` calls `t.Fatalf` and nothing else runs. The listener cleanup from `newFarmRig` still runs. Correct.
- `TestFarmFlowsOnOneLiveFarm`, when a no-farm row fails: `connect` still runs and the later flows go on. When `connect` fails, its `Fatal` from `awaitState` stops the whole test. Correct.
- `TestFarmFlowsOnOneLiveFarm`, run with `-run` selecting one subtest such as `GetsTheModulesItLacks` or `MatchesLocalAndSeesTheWorktree`: every tier is declared and `connect` runs at the top level whatever the filter. No subtest needs state an earlier one left. Correct.
- `TestFarmFlowsOnOneLiveFarm`, the loop over `cases`: `tt` is per-iteration and the subtests are not parallel, so no closure shares a variable. Correct.
- `farmRig.connect` with `r.port` set by `pair`: it starts the server on that port and waits for one farm. `startFarm` still sets the port, then connects and returns `r.server`. The other tests' behaviour is unchanged. Correct.
- `farmRig.runFallbackCase`, "low free space" and the other farm rows right after the attempt rows, while a lease from the last attempt row ("a run past the caller's deadline", `sleep 600`) may still be held:
  - `farmWait` (`internal/gateslot/chooser.go:279-297`) counts a holder by its `ExpectedSeconds`. The attempt rows ask for leases with none, so the remaining wait is 0.
  - The row's `runLogDir` is a fresh temp dir, so no history weighs in, and `pickMachine` breaks the `farm <= local` tie toward the farm.
  - At worst the lease waits in the farm's queue; the placement stays on the farm. Correct.
- `farmRig.runFallbackCase`, the `ReadWaits` check that expects exactly one record in the shared anchor's wait dir: the attempt rows write no wait record, since they lease directly. The CLI flows remove their own records and run later, in turn. Correct.
- `farmRig.runFallbackCase`, the no-farm rows on the shared rig: the tier is built in-process (`NoFarm`, `cfg.Farm.Enabled`), so the tiers declared in the shared config do not reach it. "no farm up" still sees a listener with no farm, because `connect` comes after this group. Correct.
- `runAttemptRows`: the body is unchanged and the rows already shared one farm. `makeUnreadable` removes its file in cleanup, so the prime is clean for the later flows. Correct.
- `matchLocalAndSeeTheWorktree`, the local half with `--host local`:
  - `farmBar` returns "the call's host is local" (`farmroute.go`), so the run stays here and `record.Host == ""` still holds.
  - `placeRun` prints the stay line only when the call asks for the farm, so the local log gains no line the farm log lacks.
  - The comparison never reads `Placement`. Correct.
- `matchLocalAndSeeTheWorktree`, the farm half: the local records sit in the hub's run log, and the farm runs on the same machine name. Both expected run times therefore come from one history, and with the farm idle the tie goes to the farm. Correct.
- `prebuiltCarriesTheCallersIdentity`: its premise that tier6 has no run on record still holds. The fallback rows write records to their own temp dirs, and `runFarmAttempt` writes none to the hub. Correct.
- `getTheModulesItLacks`, running after the matching flow: the prime now also holds `cmd/lym`, `internal/buildvcs`, `tagged/`, `sub/` and `wt/`, a commit, an `info/exclude` pattern, and a `core.excludesFile` that points at a temp file now removed.
  - tier0 targets `./pkg` alone, and git ignores an excludes file that is missing.
  - The `seen` set and `lastRecordHost` keep the earlier records out of its checks.
  - The farm-idle wait plus the shared history keep the run on the farm. Correct.

**Findings**

1. **LOW**, class `design`, at `internal/gatecli/farmrun_integration_linux_test.go:611-640`: a flow that fails part-way can leave the one shared farm or prime broken. Every later flow then fails for a cause that is not its own.
   - Evidence: `farmattempt_integration_linux_test.go:46-55` and `:98-102`. The "low free space" row resizes the shared farm's RAM root to 64 MB free and only then back to `16g`. If the second resize panics, the farm stays short of space for every later flow.
   - Before the change, each row had a farm of its own, so such a failure could not spread.
   - This gives no false pass, only a cascade of failures from one cause, so it stays LOW.
   - Fix: after the fallback group, check the RAM root's free space or wait for an idle farm. Or note in the test's doc that a failure there spreads to the later flows.

Outside my lens, in one sentence: the field comments on `farmRig.server` ("the farm server startFarm or reconnect last started") and `farmRig.port` ("the listener port startFarm paired on"), at `farmrun_integration_linux_test.go:82-85`, are stale now that `connect` and the shared test set them.

No throwaway repositories were created.

**Tool calls**

1. `placeTier` in `farmchoice.go` and the callers of `WriteWait`: to check whether a live farm left busy by an earlier flow changes where a fallback row is placed, and who writes wait records.
2. `weighMachines` and `wholeSeconds`: to follow the weighing for a fallback row with an empty history.
3. `ChooseMachine` and `pickMachine` in `gateslot/chooser.go`: to see how a tie and an empty history decide the machine.
4. `farmWait` in `gateslot/chooser.go`: to see whether a holder left over from an attempt row raises the farm's expected wait.
