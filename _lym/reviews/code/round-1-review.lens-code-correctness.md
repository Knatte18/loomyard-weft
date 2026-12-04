```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the NU1301 diff in `internal/gatecli`.

**Each function or branch, the case I ran, and the result**

- `nugetRestoreError(nil)` / empty log: returns `""`. Correct.
- `nugetRestoreError` on `"... error NU1301: Unable to load ...\n  Resource temporarily unavailable ..."`: returns `"NU1301"` (`line[len("error "):]`). Correct.
- `nugetRestoreError` on `"warn NU1801: ..."`: returns `""`, so a warning leaves the shortage rule alone. Correct.
- `failedOnShortage` on a failed exit-1 run with the NU1301 log: the new clause returns `""` before `resourceShortage`. Correct.
- `failedOnShortage` on exit 0 with the NU1301 log: the earlier `ExitCode == 0` clause returns `""`. Correct.
- `retryTier`, first attempt is NU1301 with exit 1:
  - marker is `""`.
  - `runnerCrash`: `CrashSignals[Signal(1-128)]` returns `""`.
  - The run is not pressured, so the first result comes back with no rerun. Correct.
- `retryTier`, first attempt is a shortage (`eagain`) and the rerun is NU1301: `retried.shortage = ""`, and `report` sets `restoreError = "NU1301"`. The label then says "so it was not rerun", but the run was rerun. Wrong; see finding 2.
- `farmRerunCause` on a farm NU1301 attempt:
  - `noVerdict` is empty and `failedOnShortage` returns `""`.
  - `runnerCrash` returns `""`, `stoppedOnSlicePressure` is false, and there are no toolSkips.
  - Result: `""`, so the attempt stands and is reported. Correct.
- `rerunAfterFarm`, farm attempt crashed (SIGABRT, no failing test) and the local rerun is NU1301:
  - `shortage` is `""`.
  - `runnerCrash(retried)` returns `""` for exit 1.
  - `restoreError` is set, so the label says "so it was not rerun", but it was rerun locally. Wrong; see finding 2.
- `budgetRerunVoid` with an NU1301 rerun: it falls through to the `packageTimes == nil` case, "its counter measured no package". Acceptable; the void reason stays true.
- `report`, failed run with NU1301 in its log: `restoreError: "NU1301"`, and the ordering of `shortage`, `crash` and `pressureStop` is unchanged. Correct.
- `report`, passing run whose log holds NU1301: `restoreError` is set, but only `failedRunLabel` reads it, and that runs only for `end.code != 0` (`closing.go:42`). Harmless.
- `failedRunLabel` order:
  - shortage, crash and pressureStop each win over restoreError, so a log that holds both keeps the stronger label. Correct.
  - With restoreError alone, the restore label prints. Correct for a farm-run attempt.
  - For a run that ran on this machine, it prints a wrong way forward; see finding 1.
- `failedRunLabel` on an ordinary test failure whose log quotes `error NU1301` (for example a test asserting on restore output): it gets the restore label and loses the plain `(exit N)`. This is an edge case and I raise nothing for it.

**Findings**

1. LOW, design. `internal/gatecli/closing.go:170-172`: the restore-failure label always offers "or pass --host local if the farm still lacks the package", even for a run that already ran on this machine. For a local run that way forward cannot help.
   - Evidence: `runEnd` carries no host (`run.go:298-302`, `816-819`). `report` has `record.Host`, which `toolSkipLine` uses (`farmroute.go:335-338`) to choose its way forward between this machine and the farm, but the diff does not pass it to the label.

2. LOW, design. `internal/gatecli/closing.go:171`, with `run.go:819`: the label says the run "was not rerun", but it can be reached by a run that was rerun.
   - Local path: a first attempt fails on a real shortage and its rerun fails with NU1301 (`tierrun.go:707-710`).
   - Farm path: a farm attempt is rerun locally after a shortage, crash or slice-pressure stop, and the local rerun fails with NU1301 (`farmroute.go:366-368`).
   - In both cases `shortage`, `crash` and `pressureStop` are empty, so the label prints "so it was not rerun", which is false.
   - The log line "the farm still lacks the package" is also misleading there, since the failing restore was the local one.

No throwaway repositories created. No tool calls made.
