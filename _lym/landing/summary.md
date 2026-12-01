# Bound the farm's RAM caches, and send a farm run the modules it lacks

The farm keeps its Go build cache, module cache, prebuilt binaries and log in its RAM root, and until now nothing bounded them:
a build cache reached 2.3 GB after one cold run, each prebuild adds a binary, and a root they filled stayed busy until someone removed them by hand.
The farm also had no module source of its own, so a run whose modules its cache lacked failed its build.
This change bounds the caches with a trim the scheduler runs between runs,
and has the caller send the modules of its `go.sum` that the farm reports missing.

## What changes

**Farm protocol** (`internal/farmwire`, protocol version 3 → 4)

- `LeaseRequest.Modules` names the module versions of the caller's `go.sum`.
  A version named only by `/go.mod` lines is `GoModOnly`.
- `LeaseAnswer.MissingModules` names those the farm's module cache lacks: the `.mod` of each, and the `.zip` unless only the go.mod is needed.
- `RunRequest.ModuleBytes` is the length of a tar stream of module cache files that opens the run's data, before the tree's tar stream.
- `Module.CacheFile` maps a version to its path under a module cache's `cache/download`, escaping upper case as Go does.
  It refuses a path or version that would leave its own directory.
  `IsModuleFile` checks a received path against that layout.
  Both ends use these, so the layout is stated once.

**Farm server** (`internal/farmserve`)

- The Go caches, the prebuilt binaries and the log share one bound, `DefaultCacheBoundMB` (8192 MB).
  Before a grant the scheduler weighs the root.
  When the caches are over the bound, or free space is under the 4096 MB floor, it grants nothing new until no run holds slots,
  and the queue report's `Hold` names the trim meanwhile.
  The trim then removes least recently used items, never a binary a live process runs (read from `/proc/*/exe`),
  until the caches hold three quarters of the bound.
- Free space still under the floor after the trim answers `busy`; any other request is granted.
  Before this change a short root answered busy at once and stayed busy.
- A grant names the request's missing modules.
  A run whose request names a module stream reads exactly that many bytes first.
  It moves each file into the module cache's download directory, keeps a file already there, and gives new files and directories to the run user.
  A stream that ends short, or holds anything but a module version's files, refuses the run.
- `lymfarm serve` takes `-test-bound <MB>` for tests.

**Caller** (`internal/farmlisten`, `internal/gatecli`)

- `farmlisten.WorktreeModules` reads the worktree's `go.sum`.
  `ModuleSource.Archive` collects the missing versions' files from `go env GOMODCACHE`,
  running `go mod download` first for any this machine's cache lacks too.
  It measures the tar stream before sending, so the run request can name its length.
- A farm request carries the module list.
  When the list would pass the 64 KiB frame cap, the run stays on this machine.
- After the grant, a module this machine can neither find nor download is a failure before the run starts.
  The run then goes to this machine's slots with the usual "not the farm" line, and the farm's slots are released.
- `gate status` shows the farm's `hold` while one is set.

## Design decisions

- **Trim granularity.**
  A build cache or prebuilt file is one item, and its modification time marks its last use, which Go's build cache and the prebuilt store set on a use.
  A module the module cache holds extracted is one item, removed whole, since one missing file would silently break it.
  It is dated by its extraction, because Go marks no later use; this bound is stated in the package doc.
  The log stays open, so the trim empties it in place.
- **Hold before trim.**
  The trim runs only with no run holding slots, so it never removes a file a running build reads.
  It runs on the goroutine whose request or release found the root idle.
  The caller's chooser already treats a set `Hold` as waiting for the last holder, so a held request moves to this machine under the existing margin.
- **Modules travel inside the run's data stream**, length-prefixed by the run request, instead of as new frame types.
  The mux and the listener's socket relay need no change.
- Only the worktree root's `go.sum` is read.
  A nested module's dependencies are not sent.

## Tests

- `TestScheduler` (tier 0): a grant over the bound waits for the holder, then one trim runs and the grant follows.
  Free space short after the trim answers busy.
- `TestChooseTrim` (tier 0): least recently used first until the target holds, an in-use binary stays, nothing goes under the target.
- `TestModuleCacheFile` and `TestIsModuleFile` (tier 0): escaping, and refusal of paths that leave the layout.
- `TestServerTrimsItsCachesBeforeAGrantOverTheirBound` (tier 1, real server in a user namespace, 1 MB bound):
  a second lease waits while the first run holds its slot, the queue report names the trim,
  and the grant follows once the first run ends, with the cache file trimmed.
- `TestServerAnswersBusyWhenATrimLeavesItShortOfFreeSpace` (tier 1): a 64 MB root answers busy after a trim.
- `TestFarmRunGetsTheModulesItLacks` (tier 1, a file module proxy the test lays out):
  a module this machine's cache holds is sent with downloads off, and the run passes on the farm.
  A module the cache lacks is downloaded and sent.
  A `go.sum` entry nobody can fetch runs the test on this machine.
- Tests that pinned protocol 3 now pin 4.

The server's sweep of leftovers at start, and its reuse of an already-mounted root, are covered by the existing `TestServerReusesItsRAMRoot`.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A farm server on protocol 4 refuses runs from a caller on protocol 3, so a revert leaves a paired farm giving no runs until it is paired again with the reverted build.
A wrong trim removes only cache files the next run rebuilds or receives again.
