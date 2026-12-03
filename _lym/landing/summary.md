# Say why no test runs a .NET tier through a root-mode farm server

The fix for `dotnet` failing to start on a root-mode farm under umask 077 came with no end-to-end test through a farm server.
This change records why none can be written today, in the doc comment of `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`, the test a reader looks at for that fault.

The fault shows only when the farm's commands run as a separate run user.
The root mode makes that user with `useradd`, hands each run's files to it and writes the farm's system directories, all of which needs real root.
Tiers run as the invoking user without root, and `lymbin.StartFarm` starts a test farm in a user namespace that maps that one uid alone,
so no test farm has a second uid for its commands to drop to.
The fault stays covered below the farm by `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask` and `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`.

## Design decisions

- No root-mode test is added.
  One could emulate the root mode in a user namespace that maps a subordinate uid range through `newuidmap` and `newgidmap`,
  which widens the test kit's `os/exec` exemption and may meet root-mode steps that fail inside a user namespace.
  That emulation is left to a change of its own.
- The finding states the structural reason, not this host's accounts, so it stays true on another gate host without root.

## Merge danger

**Door:** two-way
**Blast radius:** comment
