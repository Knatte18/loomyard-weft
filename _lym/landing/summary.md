# Farm servers of one test binary share one toolchain parent

Farm servers on one machine may now share a toolchain parent without sweeping or replacing each other's distributions.
The farm tests in `internal/gatecli` use this: the servers `startServer` starts and the one in `TestFarmListenAuthenticatesTheFarm` keep their toolchains in one directory per test binary.
The toolchain a listener sends a new farm is then sent and unpacked once per binary, not once per server.
The server `pair_integration_linux_test.go` starts keeps its own parent.
The tests that keep a farm of their own (life cycle, authentication, stalled client, farm status, .NET) paid that send for each server before.

Before this change a second server on the first one's toolchain parent would remove the staging directory of a distribution the first was still unpacking.
`farmrun_integration_linux_test.go` avoided that by giving the second server a test root of its own.

## What changes

- `farmserve` marks each live server on the toolchain parent with a shared hold on a live lock, `lymdirs.FarmToolchainLiveLockName`.
  A start removes the staging directories an earlier server left only when it can first take that lock exclusive, which means no other live server shares the parent.
  Beside a live server the staging directories stay.
- Keeping a distribution takes a second lock in the parent, `lymdirs.FarmToolchainStoreLockName`, in place of the per-process mutex on `machine`.
  The check that a version is kept and the keeping of it stay one step across every server that shares the parent, so none replaces a version another just kept.
- `lymfarm serve` takes a test flag, `-test-toolchains <dir>` (`farmwire.TestToolchainsFlag`).
  It replaces the toolchain parent that `-test-root` sets, and has no effect without `-test-root`.
- The farm tests pass that flag with a directory made once per test binary (`sharedFarmToolchains`).
  `refuseASecondFarmAndDrain` starts its second server on the first one's test root again, since the staging sweep is now safe.

## Design decisions

- The staging sweep and the live mark are one lock used two ways, so a server that crashes releases its mark with the process and never blocks a later sweep.
- A failed step on the parent at start (creating it, taking the live lock) is warned about, and the start goes on without the sweep or the mark.
  The cost of a missing mark is that a later start may remove a distribution this server unpacks, which the warning says.
- A failure to take the store lock returns an error and ends that keep of a distribution.
- The shared directory holds the toolchains and the two lock files.

## To check

- The shared build store is not shared: only the toolchain parent is.
  A cold build still happens per server, so the saving here is the toolchain send and unpack.
- The test `TestStoreToolchainWaitsForAnotherServersKeepOnTheSameParent` leaves the keep waiting on the store lock for 200 ms before it releases the lock, a fixed grace in a timing check.
- No before and after timing of the own-farm tests exists, so the change carries no figure for the saving.
  Run the package's integration tests, `go test ./internal/gatecli` with the integration tests enabled, on a farm host on the base and on this branch, and compare the own-farm tests' times.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve

The change reaches production farms too: each toolchain parent gains the two lock files, and a start's staging sweep now depends on the live lock.
`cmd/lymfarm`, `farmwire` and `lymdirs` change only to carry the test flag and the two lock names.
