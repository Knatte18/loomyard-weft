# Print the run records when the umask farm test's host check fails

`TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` failed once in a `gate test` run with an empty `Host` in its record.
The farm skipped the run because `dotnet` was not on its `PATH`, and the gate then reran the call on this machine.
The rerun passed both tests but is recorded without a host, so the assertion that they passed on the farm failed.

The test passes on the merge base, and no test reproduces that rerun on demand.
The assertion stays as it was; the change makes the next failure diagnosable.

## What changes

- `farmdotnetumask_integration_linux_test.go`: the failure message now prints every run record and the gate call's output,
  where it printed only the last record.
  A rerun on this machine then shows next to the farm's own attempt, with the gate's output, which may name why it happened.
- `farmdotnet_integration_linux_test.go`: the rig's gate-call helper prints the run records when the call exits unexpectedly,
  as the other dotnet farm test already prints its gate output.

Both changes are in test files; no production code changes.

## Design decisions

- No skip is added for a farm attempt the gate reruns locally.
  The assertion that the tests passed on the farm is the test's purpose, and a skip would hide a farm that lost `dotnet`.

## To check by hand

- When the test next fails under load, read the printed records and the gate output to find why the farm attempt was rerun.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
