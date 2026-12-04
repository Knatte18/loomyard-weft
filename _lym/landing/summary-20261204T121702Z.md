# Farm test servers of one test binary share one toolchain parent

Several `internal/gatecli` integration tests each start a farm server of their own: the listener life cycle, authentication, the stalled client, the farm status and the .NET fixture tests.
Each server kept its toolchains under its own test root, so every one of them was sent the Go or .NET distribution and unpacked it.
A second server could not reuse the first one's test root, because its start removed every toolchain staging directory, including one the first server was still unpacking.

## What changes

**farmserve.**
Every live server now holds a lock file in its toolchain parent shared (`lymdirs.FarmToolchainLiveLockName`).
A start removes leftover staging directories only when it can first take that lock exclusive, which means no other live server shares the parent.
A start beside a live server leaves them in place.
A distribution now takes its version's name under a second lock file in the parent (`lymdirs.FarmToolchainStoreLockName`), in place of an in-process mutex.
Two servers that unpack the same version at once can no longer remove the copy the other one just kept and runs from.
On a production farm only one server holds the toolchain parent, so its start takes the exclusive lock and removes the leftovers as before.

**lymfarm.**
`serve` takes `-test-toolchains <dir>`, which puts a test server's toolchain parent at that directory instead of `<test root>/toolchains`.

**gatecli tests.**
The non-root servers that these tests start get one toolchain parent, made once per test binary in its run directory.
A server that connects after a distribution is kept no longer gets it sent or unpacked again.
The second server in `TestFarmListenerLifeCycle` now shares the first server's test root.
Its RAM root is a tmpfs in its own mount namespace, and the toolchains no longer live under the test root.

## Design decisions

- The Go build cache and module cache stay per server.
  They live in the server's RAM root, which is a tmpfs mounted in the server's own mount namespace, so no other server can see it.
  Sharing them would need a server mode that mounts no tmpfs.
  Test servers would then run differently from production ones, so this change leaves the cold build per server.
- Servers that connect before the first copy of a distribution is kept are still sent it.
  The store lock makes their keeps take turns, and a later keep finds the version already there and drops its own copy.
- The root-mode .NET test keeps its own toolchain parent, because its start script mounts a tmpfs over the production path.
- The new test case in `TestRun` holds the live lock shared, standing in for another live server.
  It checks that a start then keeps the staging directory.

## Measurement

Both figures come from a whole run of `./internal/gatecli`'s integration tests on the farm machine septim, before and after the change.

| Test | Before | After |
|---|---|---|
| Whole package, wall | 67.0 s | 61.9 s |
| `TestFarmListenerLifeCycle` | 3.57 s | 16.70 s |
| `TestFarmListenAuthenticatesTheFarm` | 2.36 s | 5.66 s |
| `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` | 12.72 s | 6.00 s |
| `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason` | 3.20 s | 3.42 s |
| `TestFarmFlowsOnOneLiveFarm` | 16.47 s | 15.51 s |
| `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` | 31.89 s | 27.09 s |
| `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` | 13.57 s | 11.67 s |

Both runs passed 1160 of 1168 tests and skipped 8, the same ones.
One of the 8 is the root-mode .NET test, since septim has no `newuidmap`.
The parallel tests' figures are single runs and move with how the parallel tests overlap.
The package's wall time fell by 5.1 s.
The life-cycle and authentication tests got slower in this run.
They may now wait on the store lock while another server keeps the same distribution, but one run does not settle that.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
