# Run each named .NET test project, and show a failed run's error line

A `lym gate test` call that names several .NET test projects now runs each of them and reports them as one tier run.
Before, the projects went into one `dotnet test` command, which takes one project,
so the run failed with `MSB1008: Only one project can be specified`.
The failure report then said that no error line was read, although the log held that line.

## What changes

- Under the `dotnet` scoper, each explicit target of a call gets an invocation of its own, as the computed scopes already do.
  Other languages keep all explicit targets in one invocation.
- A tier run that fails before any test runs lists its log's last error line in the failure report.
  This held only for a run on the farm; it now holds on this machine too, for every counter.
- When one project ran its tests and the next one fails before its own, such as on a compile error,
  the report lists that project's error line.
- `docs/research/csharp-run-trial.md` and its index entry record that this fault is acted on.

## Design decisions

- The split is a property of the scope kind in `scopeKinds`, `oneTargetPerInvocation`, so no code branches on the language.
- A tier still stops at its first failing invocation, as it does for the computed scopes,
  so a failing project leaves the projects named after it unrun.
- A `vstest` run of several invocations stays on this machine, as the farm counts their output together.
  A call naming several projects therefore does not go to the farm.
- A run that did execute tests and names no failure keeps the old text,
  since an error line in its log may come from a passing test.
  The `vstest` counter tells its invocations apart, so it judges only the last one.

## Not covered

- A whole run still puts every word of a tier's `all_targets` into one command.
  A .NET tier that lists two projects there, as the example in `docs/dotnet-hub.md` does, should therefore still fail with MSB1008.
- The change was not tried with the real `dotnet` on two projects.
  To check it by hand, name two test projects in one `lym gate test --tier 0` call on a .NET hub.

## Merge danger

**Door:** two-way
**Blast radius:** gate
