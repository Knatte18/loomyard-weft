# Show why the umask 077 farm test's run left the farm

`TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` sends a C# fixture's tier to a test farm started under umask 077.
It then asserts that the run's record shows both tests passed on that farm.
It failed once under a heavily loaded test run.
The last record had an empty `Host` and `Rerun:true`.
This means the test farm's attempt ended in a way the gate reruns on this machine:
no verdict, low free space, a refusal, a resource shortage, a runner crash or a slice-pressure stop.
The failure message printed only the rerun's record, so it never said which.

The failure now prints every run record of the call, the farm attempt's own record included, and the gate's output, which names the rerun cause.
The sibling test `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` already prints the gate's output this way.

## Design decisions

- The assertion stays as it was.
  A rerun on this machine means the farm did not pass the fixture under the umask, which is what the test pins.
- No skip is added for the case where the outer test run moved the test to this machine because a farm lacked `dotnet`.
  That move does not change where the test's own `--host farm` call runs, so it is not the cause of the empty `Host`.
- No test reproduces the failure on demand.
  Run alone, the test passes with `Host` naming the farm.
  The rerun shows up only under load, so this change only makes the next failure name its cause.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
