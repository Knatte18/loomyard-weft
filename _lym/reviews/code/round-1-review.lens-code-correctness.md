```yaml
lens: code-correctness
outcome: reported
```

Task: run each function, branch and error path the diff changes with one concrete input (lens code-correctness).

**Checked cases**

Selection (`counterkinds.go`)
- `goTestSelection`:
  - One top-level name, a nested path, a subtest beneath another selected name, and names with `|`, `/`, `(` or `#01`. Correct. `QuoteMeta`'s backslash is skipped by `splitRegexp`, and top-level `|` splits into alternatives (`$GOROOT/src/testing/match.go:168-213`).
  - The same name in two packages selects a superset, never less. Correct.
- `isSubtestOf`: `TestA` against `TestAB/x`. Correct.

Counting (`counters.go`)
- `countTest`, `Outcomes`: run, pass, fail, skip, other events, and a nil map. Correct.
- A test that runs several times keeps only its last outcome, see finding 3.
- VSTest and JUnit counters return nil. Correct.

The run beside the farm (`farmbeside.go`)
- `besideRun`:
  - Start twice, start after wait, wait or stop with no start, and nil body. Correct.
  - Stop while it waits for slots or runs. Correct: the cancelled context ends both, and stop waits for the body.
- `passOutput`: nil writer. Correct.
- `announcedTree.Write`: a failed write sends no start. Correct.
- `besideFarm`: upkeep call, filtered call, and shared build not yet done. Correct.
- `runExpectedSkips`: empty list, package gone, slots refused, run refused. Correct: the tests then run after the farm.
- `listsFarmSkips`: vet step, guard `-run`, call filter. Correct. A gate-added `-skip` is not looked at, see finding 1.
- `expectedFarmSkips`: failed or abandoned record, nil list, empty list with launches, cached package. Correct. Newest record with held tests: wrong, see finding 1.
- `runsPackage`, `targetHoldsDir`: no module, module root, nested module, `./...`, `.`, import path. Correct.

Farm route (`farmroute.go`, `runFarm`)
- Fallback, refusal, cancel, no verdict, crash, and a rerun on a peer. Correct: each stops the local run, and none delays the lease's release for it.
- Carried-skip failure, budget failure. Correct.
- Budget re-run that falls back to this machine. Correct: it releases the lease, then waits for the local run.
- Budget re-run on the farm: the worktree is sent while local tests run, see finding 4.

Settling (`farmskips.go`)
- `failOnSkips`: both branches. Correct.
- `skippedTestsRun`: no skips, no `{args}`, `-args` present. Correct.
- `settleFarmSkips`: not started, cancelled, nothing missed, and local pass with missed tests. Correct. Local failure with missed tests: wrong report, see finding 2.
- `missedSkips`: test ended here, parent skipped here, parent passed without it. Correct.
- `runSkippedHere`: no slots, build failed, first or second local run. The second-run failure misreports, see finding 2.
- `withLocalRun`, `countLocalOutcomes`: farm skip then local pass, fail or skip; farm pass then local fail or skip; unseen test. Correct for one run per test, see finding 3.
- `farmSkipTally`: local run or none, parent skipped here. Correct.

Records and report
- `SkippedRerun` times and `tierRunFiguresOf`: old record with a zero start, and two local runs. Correct.

**Findings**

1. MEDIUM, design, `internal/gatecli/farmbeside.go:181-203` (with `listsFarmSkips`, `:166-169`)
   - Summary: a newer run that held a test back hides that test from the expected list.
   - `listsFarmSkips` rejects only `-run` in `run.args`, so a run whose gate-added `-skip` leaves out held or watched tests still records `farm_skips`. `expectedFarmSkips` then treats every launched package as decided by that record.
   - Case:
     - A `finalize` run records a skipped subtest of `TestPeerLinkFlows`.
     - A later `darn-write` farm run launches `internal/gatecli` with that test in `-skip`, and records a list without it.
     - The next `finalize` run finds the package decided, so the test starts only after the farm run.
   - `TestPeerLinkFlows` and `TestFarmWorktreeFlowsOnOneLiveFarm` are both `//lym:only finalize`, and the goal names both. The result stays correct, but the wait the task removes comes back for them.
   - Evidence: `farmpeerlink_integration_linux_test.go:109`, `farmrun_integration_linux_test.go:1344`, `tiers.go:236-241,346`.
   - Fix: let a record decide only the tests it could have run. For example, record the run's skipped names, and keep older entries for them.

2. MEDIUM, design, `internal/gatecli/farmskips.go:145-147` and `:197-199`
   - Summary: tests that skipped on the farm and never ran here are reported as skipped on this machine.
   - `withLocalRun` sets `toolSkipsHere`. When the local run fails, `settleFarmSkips` appends the missed farm skips to `toolSkips`. `runSkippedHere` does the same when a second local run cannot start.
   - `report` then prints "skipped N tests … on this machine … way forward: give this machine the program or capability the reason names". The farm is the machine that lacks it.
   - Case: the farm skips A (expected) and B (missed), and A fails here. The line sends the reader to the wrong machine for B.
   - Evidence: `farmskips.go:244,288-294,325-335`, `run.go:825-826`.
   - Fix: keep the missed farm skips apart from this machine's skips, and name the farm for them.

3. LOW, design, `internal/gatecli/farmskips.go:260-286` (with `counters.go`, `countTest`)
   - Summary: counts go wrong when a test runs more than once, as with `-- -count=3`.
   - `-count` is no filter flag, so such a call still moves tests here.
   - A test skipped three times on the farm gives `Skipped` 3 and `Discovered` 3. The local passes then move only one: `Skipped` 2, `Passed` +1. The old code moved all three.
   - A local test that fails once and then passes has the last outcome "passed". The tier fails on its exit code, but the record's `Failed` stays 0.
   - Evidence: `emptytier.go:23-29`, `counters.go` `countTest`.
   - Fix: keep a count per outcome for each test, or let a failure win over a later pass and move every farm skip of the test.

4. LOW, design, `internal/gatecli/farmroute.go:385` (with `rerunOnFarm`, `:491`)
   - Summary: a budget re-run on the farm reads and sends the worktree while the local run may still be writing in it.
   - Only the local fallback waits for the local run. The re-run on the farm calls `runFarmAttempt` with the plain `tree`, which reads the identity, the delta and the files again.
   - Case: a touched package is over its budget and a local test has a temporary file in the worktree. The re-run can send that file, or fail to send when it vanishes, and then falls back to this machine.
   - The change description says the local run "cannot change files while they are being read", which does not hold for this second send.
   - Evidence: `farmattempt.go`, `runFarmAttempt` (`tree.Identity`, `tree.Delta`, `tree.Write`); `summary.md`, "Design decisions".
   - Fix: wait for the local run before the re-run sends the tree, or drop the claim for re-runs and state the bound.

**Tool calls**
- Searched the `//lym:only` markers and where runs get their skips: my context had no marker of the tests the goal names, nor the source of `run.skip`.
- Read Go's `splitRegexp` and `goJSONCounter.Launches`: my context had neither the `-run` split rules nor which packages a launch list leaves out.

I created no throwaway repository.
