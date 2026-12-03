# gatecli: say why no test runs .NET tests on a root-mode farm

This change adds no test.
It extends the doc comment on `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`
to record why no test runs a .NET fixture through a root-mode farm with a separate run user.

That setup is the one that shows the fault where `dotnet` did not start:
the server's umask 077 left the kept toolchain closed to the run user.
A test farm runs commands as the test's own uid, so the existing farm test cannot show it.

The comment states what blocks a root-mode farm in a test:

- The root mode creates its run user with `useradd`, hands the run's files to that user and writes the farm's system directories.
  All of that needs real root, and tests run as the invoking user without it.
- The user namespace a test farm starts in maps that one uid alone, so there is no second uid for commands to drop to.

## Design decisions

The fault stays covered below the farm by `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask`
and `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`.

Emulating the root mode in a user namespace, using the host's subordinate uid range with `newuidmap` and `newgidmap`,
is not attempted here.
It would widen the `os/exec` exemption that `lymbin` holds under the test-isolation rules,
and some root-mode steps may fail inside a user namespace.
That risk calls for a change of its own.

## Merge danger

**Door:** two-way
**Blast radius:** `gatecli`
