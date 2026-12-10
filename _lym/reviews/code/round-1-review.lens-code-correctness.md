```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes on concrete inputs. One branch is wrong.

**Branches run**

1. `TestGateTest_DetachedRun_FrontLifeCycle`, reading the lease file. The new `ok` check fails at once when no lease exists; before, the zero record went on. **Correct.**
2. The computed `joinCap` when `time.Until(first.Deadline)` is 2.537 s. The cap is `3.037s`, which `time.ParseDuration` reads in the helper (`test_integration_test.go:216-219`). The join renews the lease on joining (`detachfront.go:640`). The call ends about 500 ms past `first.Deadline`, which already holds the first call's grace (`detachfront.go:865`). **Correct.**
3. The computed `joinCap` at a boundary. When the first lease lapses up to 500 ms before the join, the cap is between 0 and 500 ms. The join refuses a lapsed lease (`detachfront.go:433`), so a fresh run starts and the `joined.dir != run.dir` Fatal names it plainly. When it lapses more than 500 ms before the join, the cap is negative, for example `-200ms`. That parses into a negative keep-warm cap, so the call takes an untested path, but the run was already abandoned and the step fails either way. The old fixed 4 s cap failed in the same case. **No new failure.**
4. Whether the join step still catches a broken renewal on a loaded machine. Without a renewal, the runner ends within one 50 ms lease read of `first.Deadline`. The test checks it at `first.Deadline` + 500 ms + the call's exit. If load delays the runner past that, the check passes when it should fail, but it never fails a correct join. The old 4 s cap's margin varied with the runner's start and could be smaller. **Correct, no flake brought in.**
5. `TestRunBuild` row `ABuildThatEndsInTime`, unit 1 min. The build exits 0, no timeout line appears for `BuildTimeoutLine(1m)`, and it runs once. **Correct.**
6. `TestRunBuild` row `AFailedBuildIsNotRerun`, unit 1 min. It exits 1, one run, no timeout line; the 200 ms race that failed call A01 is gone. **Correct.**
7. `TestRunBuild` crash rows, unit 1 min. The rerun announcement is fixed at "in 0s" and does not depend on the unit, so 2 runs and the right exit hold. A broken rerun that hangs would now wait 1 min instead of 200 ms, but only on a real defect. **Correct.**
8. `TestRunBuild` row `ABuildThatOutlivesItsTimeout`. `wantTimedOut` keeps 200 ms, and both the run and the timeout line are computed with that unit. **Correct.**
9. `TestGateTest_LiveFlowsOverOneHub` timeout row with the 1 s unit. Input: a loaded machine where the stand-in's exec and record take longer than 1 s from the tier's start. The timeout kills it before it writes its record. `g.standIn` then waits its 30 s `eventually` for a record that never comes and fails the row (`test_integration_test.go:488-499`, `:517`). **Wrong:** a race that 3 s held much further off.
10. The `//lym:only parent-align finalize` lines. All four sit in the comment group directly above their `func Test…` line, which is where `FindOnlyTests` reads them (`impactset/only.go`). The Python test has no doc comment, so the marker is its whole comment group. **Correct.**

**Findings**

- **MEDIUM, design**, `internal/gatecli/test_integration_test.go:1095`.
  The 1 s unit is a bound a loaded machine can reach before the held stand-in execs and records itself. If it does, the timeout kills the stand-in first, `g.standIn` never sees a record, and the row fails after the 30 s `eventually`.
  - The row's own comment says the unit exists to give the stand-in time to start and record. The diff cut it from 3 s to 1 s and dropped "under a loaded machine".
  - Evidence: `test_integration_test.go:488-499` (standIn), `:517` (the 30 s `eventually`), `:54` and `:321` (the hold stand-in records, then sleeps). Call A01 in the report shows a trivial shell build passing 200 ms at a load of 16.6.
- **NIT, design**, `internal/gatecli/detachfront_integration_test.go:82-84`.
  The `joinMargin` comment says the margin lets the runner read the renewed lease. What the step depends on is the other case: that without a join, the runner would have read the lapsed first lease within the margin.

Tool calls:
1. The helper's cap parsing (`test_integration_test.go:200-235`) and `requireLive`: my context lacked how a computed `0s` or negative cap is read, and what `requireLive` checks.
2. `runningGate.standIn` and the hold stand-in's behaviour: my context lacked what happens when the stand-in is killed before it records.

I created no throwaway repositories.
