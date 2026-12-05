# The farm skips the dotnet packages test when dotnet errors on its shared-memory folder

`farm-dotnet-shm-skip` · Task · bug, farm, dotnet

Depends on: [`farm-ssh-without-root`](design-farm-ssh-without-root.md), [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md)

## Seen (board tidy 20261205T182936Z)

The upkeep gate's tier1 run on the farm (septim) skipped `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`.
`dotnet nuget locals` exited 1 there: creating the `NuGet-Migrations` mutex, `mkdirat` on
`/srv/lf/v8fg/home/.dotnet/corefx/Runtime/SharedMemory/.dotnet/shm/session0` returned `ENOENT` (`farmdotnet_integration_linux_test.go:245`).
The program ran and failed, yet the test skipped and the gate reported no failure.

## Idea

Make the farm's dotnet home hold what `dotnet` needs to create its shared-memory folders, so the test runs on the farm.
And let a skip cover only a missing program: a program that runs and errors fails the test.
