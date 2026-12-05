# Farm test servers of one test binary share their language caches

The farm servers that one `internal/gatecli` test binary starts now keep every language's caches in one directory per binary.
Before this change, each test that ran its own farm (life cycle, authentication, stalled client, farm status, .NET) started a server with empty caches in its own RAM root.
So every such test began with a cold Go build cache, an empty module cache and, for .NET, an empty NuGet folder.
The toolchain parent was already shared per binary; the caches are now shared beside it.

Production farm servers are unchanged.
Their Go build cache, module cache and NuGet folder already sit in the RAM root, and every run of every hub shares them.
The per-call kept build stays keyed by the gate call, since it holds one tree and another task's tree cannot reuse it.

## What changes

- `lymfarm serve` takes a test flag, `-test-caches <dir>` (`farmwire.TestCachesFlag`), which takes effect only beside `-test-root`.
- `farmserve.Options.SharedCaches`: after the start's sweep, a non-root server replaces each language's cache directory in its RAM root with a link to the directory of the same name under `SharedCaches`, creating that directory if needed.
  The runs' settings, the dependency keep and the lacking-dependency check reach the shared caches through those links.
- A trim walks each cache from its path in the root and follows no link.
  So a server never removes a cache file that another server's run may be reading, and the shared caches do not count against a server's bound.
- `internal/gatecli` test rigs pass the flag through `sharedFarmFlags`, beside the shared toolchain parent.
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` sets `ownCaches` and keeps its caches in its own RAM root, because it checks what a farm with empty caches lacks.
- `lymtemp`'s `Remove` now makes every directory under the run directory writable by its owner before removing it, as the sweep already did.
  The shared Go module cache now lives in the test binary's run directory, and Go extracts modules read-only, so a plain `RemoveAll` would fail on it.

## Design decisions

- The cache directories are links in the RAM root rather than a second cache path passed through `farmserve`.
  Every cache path is derived from the root, so links share the caches without changing any of those paths, and the start's sweep already keeps entries with the cache names.
- A link that cannot be made is logged as a warning, and that cache stays in the root, unshared.
  This mode exists only for tests, and an unshared cache is slower but still correct.
- The root-mode .NET test still starts its own farm through `lymbin.StartRootFarm` and keeps its caches.

## Timing

One run of the package's integration tests on the farm machine (septim) before the change and one after, with the same flags.
The figures are the `--- PASS` and package lines of the test output.
Each test's time includes its wait for the binary's semaphore on heavy process trees, so it depends on the order in which the parallel tests got that semaphore as much as on the work the test did.

| Test | Before | After |
|---|---|---|
| `internal/gatecli` test binary | 53.77 s | 50.61 s |
| `TestFarmListenerLifeCycle` | 6.56 s | 21.55 s |
| `TestFarmListenAuthenticatesTheFarm` | 9.71 s | 16.54 s |
| `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` | 6.61 s | 14.90 s |
| `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason` | 3.08 s | 9.80 s |
| `TestFarmFlowsOnOneLiveFarm` | 16.66 s | 21.56 s |
| `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` | 10.80 s | 11.02 s |
| `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` (own caches) | 29.87 s | 30.52 s |

The binary as a whole finished 3.16 s sooner, but the own-farm tests each took longer, so these two runs do not show that sharing the caches saves time.
With one sample on each side, the numbers cannot separate the cache's effect from the order in which the parallel tests ran.
Both runs had the same one failure, `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests`: `newuidmap` may not write `uid_map` on that machine.
That fault exists without this change and is tracked separately.

## To check

- Whether shared caches save time for the own-farm tests is still open.
  Several runs of the package on each side would separate the cache's effect from scheduling noise.
- The shared caches lie in the test binary's run directory, and so on the filesystem that directory is on.
  Each server's own caches lived in its tmpfs RAM root.
  On a machine whose temp directory is on disk, cache reads and writes in these tests go to disk.

## Merge danger

**Door:** two-way
**Blast radius:** lymtemp

The only change on a production path is `lymtemp`'s removal of a process's run directory, which now opens read-only directories before it removes them.
`farmserve`'s new option has an effect only in the non-root test mode, and only when the test flag names a directory.
