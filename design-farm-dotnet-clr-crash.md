# A .NET test run on a test farm crashes the CLR now and then

`farm-dotnet-clr-crash` · Task · bug, farm, dotnet · starting · Worktree-Create

Depends on: [`gatecli-speed-rest`](design-gatecli-speed-rest.md)

## What was seen

`dotnet test` of the C# fixture in `internal/gatecli`'s farm tests, run on a test farm, ended with:

```
Fatal error.
Internal CLR error. (0x80131506)
Aborted
```

The gate reads exit 134 as a runner crash on the farm and reruns the tier on this machine, where it passes, so the farm test fails on the run's host.

## How it was reached

- `lym gate test --wait --no-carry --host local --tier <1|2> ./internal/gatecli -- -count=1 -v`, which runs the `//lym:only upkeep` .NET farm tests since it names no gate key.
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks/TheFarmGetsWhatItLacksOnce...`: the second of its two farm runs, on a farm whose caches the first run filled, crashed in two of the five calls that reached it on the ts-gatecli-farm branch (once with that farm started under umask 077, once without); its first run passed each time.
- ts-gatecli saw the same CLR crash in a tier2 .NET farm run.
- No crash showed in four calls on main at e7e532502.

## Open

Whether the cause is the farm's handling of the kept .NET toolchain, two .NET farms of one test binary sharing the toolchain parent, or load on the host.