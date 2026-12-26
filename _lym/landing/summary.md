# Run a whole .NET tier once per project its all_targets names

`dotnet test` takes one project, but a whole run put every word of `gate.tiers.<tier>.all_targets` into one command.
A tier naming two projects there, as the example in `docs/dotnet-hub.md` does, would fail with `MSB1008` on every whole run.

## What changes

- Under the `dotnet` scoper, a whole run of a tier whose command takes targets runs the command once per word of `all_targets`.
  It reports them as one run and stops at the first project that fails, as a call naming several projects already does.
- The green record judges the invocations of one module together.
  A pass is whole when they ran exactly the targets of a whole run, so a run split over projects is recorded, reused and carried over inert files as before.
  A pass of only some of the projects, or with one narrowed to some classes, is not recorded as whole.
- The .NET hub guide says how `all_targets` is split.

## Design decisions

- The split follows the existing `oneTargetPerInvocation` property of the .NET scope kind, so other languages are unchanged.
- A value of `all_targets` that holds a word starting with `-`, such as `All.sln -c Release`, still goes into one command:
  split, the option would lose its project.
  Such a value that names several projects still fails, and the guide says to put options in `command`.
- A run over several projects stays on the calling machine, by the existing rule for `vstest` runs with more than one invocation.
  The guide names a solution file as the way to a whole run that may go to the farm.
- Call sites that name every project of `all_targets` explicitly, in the same order, now also record a whole pass.

## To check by hand

- The `MSB1008` failure was read from the code, and a whole run over two real .NET test projects was not tried with this change.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
