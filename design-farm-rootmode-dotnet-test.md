# A test runs a .NET tier through a root-mode farm server

`farm-rootmode-dotnet-test` · Task · enhancement, farm, dotnet, testkit · draft

Depends on: [`farm-dotnet-exec-denied`](design-farm-dotnet-exec-denied.md)

## Seen (2026-12-03, farm-dotnet-exec-denied)

`farm-dotnet-exec-denied` fixed `dotnet` not starting on the farm: the root-mode server's umask 077 left the kept toolchain closed to the separate run user.
Its board entry asked for a tier2 test that runs a .NET tier through a farm server, and the run built none:
every farm test in the gate runs a non-root server whose commands run as the server's own uid, where owner bits suffice, so no such test can show this fault.
The fix is covered by tier0 `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask` and tier1 `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`.

## Idea

Add a test that starts a root-mode farm server with a separate run user and runs a .NET tier through it,
after checking which tier, if any, may run a root-mode farm on the gate host.
