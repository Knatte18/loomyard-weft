# gate test: name each run's host, keep missing-program skips off green

A `lym gate test` tier placed on a farm host that lacked a program, such as `dotnet`,
passed with the tests that needed it skipped.
The call exited 0, its output named no host, and the next call carried that pass as green.
A failed farm run named no host either, so someone reproducing it locally could not tell it had run elsewhere.

## What changes

- The tier summary line names the host after the scope form: `host local` or `host farm:<machine>`.
  A carried tier names none.
- The failure report's entry for a farm run names the farm machine and `--host farm`, which repeats the run there.
- A passing farm attempt in which a test skipped for a program missing from the `PATH` is rerun once on this machine.
- The line announcing that rerun gives the number of such tests and the first one's name and reason.
- A local run with such a skip, the rerun included, also prints a line after its summary line with those details
  and a way forward: put the program on this machine's `PATH`.
  A farm run that is not rerun prints the same kind of line, with `--host local` as its way forward.
- A pass with such a skip is not recorded in the green record, so a later call runs the tier again.
- Farm runs set `LYM_FARM_RUN=1` (`farmwire.RunEnv`) for every command they start.
  `TestRunnerNamespacesAndMounts`, the `TheProcessCap` row of `TestRunnerMode`
  and `TestFarmRunGetsTheModulesItLacks/AModuleTheCallerCannotGetRunsTheTierHere`
  failed inside a farm run, and now skip there with a stated reason through `farmkit.SkipInsideFarmRun`.

Closes #385
Closes #387

## Design decisions

- Farm placement is not matched to the programs a test needs.
  The skip is detected after the run, and a passing farm attempt is rerun locally.
  That rerun is the tier's one rerun in the call.
- A skip does not change the exit code.
  If the program is missing on this machine too, the call still exits 0; the printed line and the unrecorded pass remain.
- A failing or timed-out farm attempt stands and is not rerun for a skip.
- Detection reads the wording of the test's output: the `go-json` counter matches the last line a test printed
  before its skip event against `missingToolSkip`
  (`not on PATH`, `not found in $PATH`, `no <program> on PATH` and their variants).
  A skip worded otherwise counts as an ordinary skip, and so does one followed by further output, such as from a cleanup.
- The `vstest` counter reads no skip reasons.
  A .NET test tier counted by `vstest` therefore gets no rerun, no warning line and no block on recording for such skips.
  Go tests that skip for a missing `dotnet` are covered.

## To check by hand

- The tests added here cover the rerun decision in `farmRerunCause` and the unrecorded pass with a local stand-in.
  None drives a farm attempt with such a skip through to its local rerun:
  run a tier with such a test on a farm host that lacks the program.
- Run the three farm tests above inside a farm run and confirm that they skip.
  `LYM_FARM_RUN` is set by the farm's runner, so the farm machine needs a `lym` build with this change.

## Merge danger

**Door:** two-way
**Blast radius:** gate
