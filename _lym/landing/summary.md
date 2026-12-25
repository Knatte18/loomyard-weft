# Report a trial of five runs in a C# repository

Adds `docs/research/csharp-run-trial.md` and lists it in the research index.
The change is documentation only.

The report follows five real tasks on a C# sandbox repository from start to landing:
time and cost per step, where each test run happened, and what stopped or slowed them.
All five landed with no stop.
It names two faults to fix, each with the code that decides it:

- The cost, timing and landed-runs reports read no run of a repository whose working directory is below its root.
- A test call naming two .NET test projects fails without saying why.

Limits of the trial, which the report states where they apply:

- The task whose first version was to break an existing test did not break it, so recovery from a failing test is untried.
- No C# test run reached the remote test machine; the likely cause is a setting, and it was not tested.
- The cost of the first run could not be read.
- The Go runs on record are all larger than the C# ones, so the comparison is loose.

## Merge danger

**Door:** two-way
**Blast radius:** docs
