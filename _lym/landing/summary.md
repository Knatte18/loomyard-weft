# Farm: open kept toolchains to the run user, so dotnet starts

A .NET test run sent to a root-mode farm ended at once with exit 127 and `sh: 1: dotnet: Permission denied`.
`docs/research/farm-dotnet-live-trial.md` records that run.

## Cause

The farm server started over SSH inherits `umask 077`.
The program `renderFarmStartProgram` sends sets that umask for the start script it writes,
then starts the script with `setsid` in the same shell.
`storeToolchain` unpacks a sent distribution with each file's sent mode and directories at 0755.
The umask masks both, and the function reset the mode of the distribution's root directory alone.
The .NET host and every directory below the root therefore stayed 0700, owned by root.
A run's commands run as the farm's run user.
That user could stat the host but not execute it, so dash's PATH search reported "Permission denied" and exit 127.

## Change

- `openToEveryUser` in `internal/farmserve/provision.go` walks a distribution.
  It gives every directory and every file its owner may execute mode 0755, and every other file 0644.
  It follows the rule the dependency cache already applies to the package files it keeps.
- `storeToolchain` applies it to a new distribution before the distribution takes its version's name.
  When a send finds the version already kept, it opens that kept copy too.
- `prepareInstallDirs`, run at every root-mode start, opens each distribution already kept in the toolchain directories.
  A farm that kept a closed copy before this change reports that version as held, so the hub never sends it again.
  This repair at server start reaches such a copy once the farm's server is updated.

## Design decisions

- The fix sits in the farm server, not in the start program's umask.
  The server's own files, such as its pairings and log, keep the restrictive umask.
  The toolchain is the one tree the server writes for another user without setting modes or ownership explicitly.
- The new test, `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask`, sets the process umask to 077.
  It covers a new send and a send over a kept copy whose modes are closed.
  It does not run in parallel, since the umask belongs to the whole process.
  `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` gains a kept 0700 copy that the start must open.
- No new end-to-end test runs .NET through a farm server.
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` already runs a C# fixture's tests on a test farm.
  That farm runs commands as the server's own uid, where the owner bits suffice, so no such test can show this fault.
- The timed farm and local runs of the .NET hub are left out, and the trial report is left unchanged.
  Those runs use the installed farm server, which gets this fix only after it lands.
  They are filed for a run after the farm is updated.

## Merge danger

**Door:** two-way
**Blast radius:** farm
