```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

## Function / branch list

1. `skippedTestsRun`, empty `skips` → `false`, so the run keeps the old whole-tier rerun. Correct.
2. `skippedTestsRun`, a vstest or junit counter whose `selectTests` is nil → `false`, whole rerun. Correct.
3. `skippedTestsRun`, a command with no `{args}` → `false`. With no `{targets}`, `narrowToPackages` gives `false`. Correct.
4. `skippedTestsRun`, a skip of subtest `TestA/sub` → name `TestA`, so the whole of `TestA` runs here. Runs more than skipped, which is safe. Correct.
5. `skippedTestsRun`, skips in two packages of one module → one invocation with both targets and `-run ^(TestA|TestB)$`. Both names reach both packages, which is safe. Correct.
6. `skippedTestsRun`, the caller's `-run X` or `-run=X` in args → the gate's `-run` comes last and wins. The skipped tests ran under the caller's filter, so they still run. Correct, but see finding 4.
7. `skippedTestsRun`, the caller's `-skip`, the watch `-skip` or `-count` → kept, and they do not exclude the moved tests. Correct.
8. `skippedTestsRun`, the caller's args hold `-args foo` → `-run ^(…)$` lands after `-args`. **Wrong (finding 2).**
9. `skippedTestsRun`, shell quoting → `quoteAll` quotes `^(A|B)$` as one word. Correct.
10. `runFarm`, an upkeep call with no `--host` → `skipsStand`, as before. With `--host farm`, `movable` is computed. Correct.
11. `runFarm`, a farm result with `noVerdict`, a shortage, a crash or pressure plus skips → a cause is set and the whole tier reruns. `movable` is ignored. Correct.
12. `runFarm`, `failOnCarriedToolSkips` fails a result with a carried-program skip → its exit is not 0, so nothing moves. Correct.
13. `runFarm`, `checkBudget` fails the result on a budget finding → nothing moves. The result keeps the farm's skips, and the line says "so those tests did not run". The tier fails anyway. Correct.
14. `runFarm`, the call is cancelled after `checkBudget` → nothing moves, and the report halts the call. Correct.
15. `runSkippedHere`, no local slot (`acquireSlot` nil), the slot refused, or `the run on this machine could not start` → the cause path. `again.buildFailed` is false, so `result` stays exit 0. **Wrong (finding 1).**
16. `runSkippedHere`, the local build fails → exit is `e.buildExit` and the cause joins. The line does not name the build log. **LOW (finding 5).**
17. `runSkippedHere`, the local build is refused (`built.refusal`) → `tierResult{}` with a cause, so the tier answers green. Same defect as finding 1.
18. `runSkippedHere`, the local run times out, is capped, or a memory guard stops it → `ForcedExit` makes the exit nonzero, so the tier fails. Correct, and strict.
19. `runSkippedHere`, a local shortage or runner crash → nonzero exit, so the tier fails with no rerun. Strict but sound, so no finding.
20. `runSkippedHere`, the call is cancelled during the local run → nonzero exit, and the report halts. Correct.
21. `runSkippedHere`, the moved tests pass → `toolSkips` becomes `nil` and `toolSkipsHere` is set, so the pass is carried. Correct.
22. `runSkippedHere`, a moved test skips here too → the skips are this machine's, and `report` gives `host=""`. Correct.
23. `runSkippedHere`, a moved test fails → failures, `Failed` and causes merge, and the exit is taken. `Discovered`, `Passed`, `Skipped`, `Launches`, `Host` and `WallSec` keep the farm's values. **Partial (finding 3).**
24. `report`, `toolSkipsHere` → the line says "this machine" and gives the local way forward. Correct.
25. `missingCapabilitySkip` with `observeTest`, on `an area needs Landlock ABI 9…` and `…user bus…` → a tool skip. Correct.
26. `describeToolSkips` and `toolSkipLine`, the wording change only. Correct.

## Findings

1. **BLOCKING · design** · `internal/gatecli/farmroute.go` `runSkippedHere` (cause branch, lines 314–323 of the current file).
   When the moved tests cannot run here, the tier answers green (exit 0) while those tests never ran. This happens when slots are refused or busy, the slot wait fails, the local build is refused, or the attempt is refused to start. The tier is only marked not carried.
   The old path, `rerunAfterFarm`, returned `runEnd{code, halt: true}` when `acquireSlot` failed (farmroute.go, the `rerunAfterFarm` lease-nil branch).
   So the change brings back what issue #420 reports: a gate that left a test unrun reads green.
   Evidence: `rerunOnLocalSlots` returns `tierResult{}` with a cause for no slots, a build refusal and a start refusal. `runSkippedHere` changes `ExitCode` only when `again.buildFailed` is set.

2. **MEDIUM · design** · `internal/gatecli/farmroute.go` `skippedTestsRun` (`narrowed.args = append(slices.Clone(run.args), selectTests(names)...)`).
   When the caller's `{args}` hold `-args …`, the appended `-run ^(…)$` comes after `-args`. `go test` hands everything there to the test binary unparsed.
   The binary knows only `-test.run`, so it exits 2 with `flag provided but not defined: -run`. A farm pass then turns into a local failure, and the moved tests never run.
   Evidence: `narrowed.args` at farmroute.go line 294; `renderTierCommand` puts the args verbatim into `{args}` (tiers.go).

3. **LOW · design** · `internal/gatecli/farmroute.go` `runSkippedHere`, the merge into `result.record`.
   The record and its summary line keep the farm's `Discovered`, `Passed`, `Skipped`, `Launches`, `WallSec` and `End`, with `Host` naming only the farm machine.
   A moved test that passed here still counts as skipped, and the local launches and time are missing. On a failure, only `Failed` is added, so the counts no longer add up.
   Evidence: tierrun.go lines 464–470 set those fields per attempt; `runSkippedHere` merges only the failure fields.

4. **LOW · design** · `internal/gatecli/farmroute.go` `skippedTestsRun`.
   A caller's `-run 'TestA/sub1'` is overridden by `-run ^(TestA)$`, so the local run also runs subtests of `TestA` that the caller's filter left out. Those subtests can fail the tier although the caller excluded them.
   Evidence: farmroute.go lines 282 and 294. `go test` takes the last `-run`.

5. **LOW · consistency** · `internal/gatecli/farmroute.go` `runSkippedHere`, the build-failure branch.
   The failing cause says only "the build on this machine failed". It gives no pointer to `e.buildFailure`, which the budget re-run's line names ("since the build failed; see %s", budget.go `budgetRerun`).
   `report` does not call `reportBlocked`, because `result.buildFailed` stays false, so no line names the build log.

Tool calls:
- One grep in `internal/gatecli` for where `noVerdict`, `TimedOut` and the stop flags are set, and how a local attempt's exit is forced. The context lacked how a local timeout or memory stop maps to the exit code (tierrun.go 447–470).

No throwaway repository created.
