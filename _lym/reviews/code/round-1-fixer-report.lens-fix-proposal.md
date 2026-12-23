```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed.

**1. MEDIUM. F1: `failedWithoutResults` in `internal/gatecli/farmattempt.go`, and the early `return false` in `faultedOnFarm` (`internal/gatecli/farmfault.go`).**

A non-zero exit with no results file is not always the tree's failure. The proposal counts it as judged even when the farm's own state killed the runner before it wrote the file.

Concrete case: a `results: junit` tier's runner on the farm exits 134 or 139 (a crash signal), or dies with `cannot fork` in its output, and writes no file.
- `AttemptEndOf` returns `EndNoResultsFile` (`lymnet/farmcore/attempt.go:66-67`), because only low space, cache fault and refusal come before it.
- `ExitCode != 0`, so `failedWithoutResults` is set.
- The rerun on a peer ends the same way, so `faultedOnFarm` returns false before it looks at the shortage.
- `markRerun` sets `result.crash` or `result.shortage` from `runnerCrash` and `failedOnShortage`. `noVerdictResult`'s record has `ExitCode` 1, not 134, so `runnerCrash` finds nothing.
- A crash is therefore counted as judged and goes to a fixer. `shortage` has no case in `unjudgedRuns.add`, so that run is judged too.

Before this change both were farm faults. On the hub's machine, the crash would be an unjudged `RunnerCrash`, because `junitCounter.readInvocation` keeps exit 134.

A guard kill for slice pressure has the same hole if the kill stops the runner before it writes the file. The `noVerdict` branch copies `result.GuardKills` into the record but never sets `slicePressure`. I did not verify that the guard watches a pytest or node process.

A narrower condition would avoid all three. Set the field only when the exit is not a crash signal, the log holds no shortage marker and the run had no guard, process-cap or memory-cap stop.

**2. LOW. F4: the `stoppedOnSlicePressure` arm of `faultedOnFarm`, with `failedRunLabel` in `internal/gatecli/closing.go`.**

The arm is also true when the first attempt ended on a crash or a shortage and the rerun was the pressure stop. `pressureStop` is false then, so the label reads `no verdict from the farm in its run and its rerun`. That is wrong, because the first attempt ran and crashed. `runEnd.farmFault`'s comment says the same thing ("kept the run and its rerun from a verdict").

The other proposals I checked (F2, F3, F5-F7, F9-F15) gave me no concrete case. F4's premise that `record.Host` means a farm run holds: the only assignment in `internal/gatecli` is `farmattempt.go:776`.

Outside my lens: the gate runs shown did not run the tier1 farm integration tests of `internal/gatecli`.

Tool calls:
- One grep over `lymnet/farmcore/attempt.go` and `internal/gatecli`: `AttemptEndOf`'s case order and the writers of `record.Host` were not in context.

No throwaway repositories created.
