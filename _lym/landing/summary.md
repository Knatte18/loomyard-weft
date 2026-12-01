# Farm: bound the RAM caches and send the modules a run needs

The farm's Go build cache, module cache, prebuilt binaries and log now share one bound in the RAM root, and a caller sends the farm the modules a run needs.
A run on the farm no longer needs module source on the farm's machine, and a farm kept busy no longer fills its tmpfs.

## What changes

**Bound and trim (`internal/farmserve`).**
The Go caches, the prebuilt binaries and the log are bounded together at `DefaultCacheBoundMB`.
A grant that finds them over the bound, or the RAM root's free space under its floor, holds every new grant until no run holds slots.
The trim then removes least recently used items until they hold three quarters of the bound.
A file's last use is its modification time.
A binary a live process runs is never removed.
An extracted module is one item and is removed whole; the log is emptied in place.
After the trim, a root whose free space is still under its floor answers busy, and any other root is granted.
The farm's queue report carries the hold, and `lym`'s farm status shows it as `hold`.

**Module request (`internal/farmwire`, `internal/farmserve`, `internal/farmlisten`, `internal/gatecli`).**
A lease request carries the module versions the worktree's `go.sum` names, and the grant names those the farm's download directory lacks.
A module needed whole lacks its `go.mod` or its zip there; a version whose `go.sum` lines all name its `go.mod` needs the `go.mod` alone.
The caller runs `go mod download` for the missing modules its own cache lacks, then sends their `cache/download` files as a tar stream that opens the run's data, ahead of the tree.
`RunRequest.ModuleBytes` gives that stream's length.
A module the caller can neither find nor download is a failure before the run starts, and the tier runs on local slots.
A lease request over the farm's frame cap stays local for the same reason.

**Protocol version.**
`ProtocolVersion` rises from 3 to 4, so a caller and a farm built from different commits no longer agree.
Both sides must be rebuilt together before a farm-routed tier run.

**Local-only changes.**
`lymfarm` takes `-test-bound <MB>` in its test-only mode, and the RAM root is opened with the bound.
A server with no RAM root refuses a grant, as before.

## Design decisions

- The trim runs at grant, after active runs end, so no run loses a cache file it is using.
  A trim holds new grants back for at most the longest active run.
- An extracted module counts as used when it was extracted, since Go marks no later use of it.
  A module in use can therefore be removed first once the bound is reached; the next run fetches it again from the caller.
- The farm's module cache serves builds through the file proxy at its `cache/download` with `GOSUMDB` off, so the caller's `go.sum` lines decide what a run may build.

## Check by hand

- The grant's pressure measurement walks the caches while the scheduler's lock is held, in `internal/farmserve/scheduler.go`; look for a long walk stalling other callers' requests.
- The refusals of the module receive path in `internal/farmserve/modules.go` (a path outside a module's own directory, a file of another kind, a stream of the wrong length) have no test of their own.
- The trim's choice among item kinds (build cache file, prebuilt binary, extracted module, log) is covered only in part by `internal/farmserve/trim_test.go`.
- The trim's target of three quarters of the bound is not pinned by a test that fails when it changes.

## Merge danger

**Door:** two-way
**Blast radius:** farm

Callers' farm-routed tier runs are affected too: the protocol version changed, and a mismatched caller and farm cannot run a tier together.
