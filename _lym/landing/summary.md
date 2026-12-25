# docs/research: report five runs in a C# repository, start to landing

Adds `docs/research/csharp-run-trial.md` and its entry under the languages group of `docs/research/README.md`.
No code changes.

The report asks what stops or slows a run in a C# repository between its start and its landing.
It covers five real C# changes on the sandbox hub `cs`,
with time and cost per row, the gate calls and where they ran, and a comparison with Go runs already on record.

All five runs landed with no stop.
The report names two faults, each with the code that decides it, and leaves both unfixed:

- the cost, timing and landed-runs reports read no run of a hub anchored in a subdirectory;
- a gate call naming two .NET test projects fails without saying why.

What the trial does not show:

- how a C# run recovers from a failing test, since the change meant to break one raised its expected count in the same step;
- how C# gates behave on the farm, since every gate call ran on the local machine.

To check by hand:

- The code cited for fault 2 in `docs/research/csharp-run-trial.md`:
  the report says the MSBuild error line is lost in `vstestCounter.Unparsed` (`internal/gatecli/counters.go`)
  and `tierFailedRun` (`internal/gatecli/failurereport.go`), not where the resulting message is printed.
  Confirm that these two decide it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
