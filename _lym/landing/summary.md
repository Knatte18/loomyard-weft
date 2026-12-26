# Wait out a farm with no verdict, and make halt reasons readable

`Darn-Write` and `Code-Burler-Fix` stopped at once when the farm gave their verify no verdict,
though nothing was wrong with the code and the farm often came back by itself.
Their verify now pauses and runs the same command again until a run judges the code.
The red-first check of a bug fix waits the same way.
The row halts as before once the pauses add up to four hours, and the reason then says how long it waited.

Two faults in the halt reasons are fixed as well:

- A long budget finding is no longer cut mid-figure or mid-word.
  The failure report cut each line at 300 bytes, so a log held a cut copy beside the whole finding,
  and the reason quoted both.
- A `Darn-Write` reason has one way forward.
  When the reason already names one, only the resume step follows it.
  The quoted log is left out of a reason, which names the log's path instead.

Closes #555
Closes #562

## Design decisions

- The pauses start at two minutes and double to fifteen.
  The limit of four hours counts the pauses alone, not the command's own runs.
- The wait is opt-in for each caller of `Verify`.
  The guard pass does not wait, since the row's pass stands without its verdict.
  The run of failed tests alone does not wait either, since the full command follows it.
- `GateResult.Waited` carries the paused time, and the session's deadline moves by it,
  so an outage takes none of the writer's time.
- The status line shows `verify waiting for the farm` during a pause.
- `TestVerifyGate_TerminalOnlyForARunnerCrash` is renamed to `TestVerifyGate_TerminalOnlyWhenNoTestJudgedTheCode`,
  and its table now covers a farm that returns within the limit and one that does not.

Not run by hand: a wait against a real farm outage.
The tests use a stand-in for the farm's output and for the pauses.

## Merge danger

**Door:** two-way
**Blast radius:** moderate
