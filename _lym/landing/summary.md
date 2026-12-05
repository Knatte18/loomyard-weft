# Dobby trims the Go build cache by itself

`~/.cache/go-build` grew to 306 GB on one machine, because the trim in `internal/buildcache` ran only in the `buildcache` segment of a hand-run `lym cleanup --apply`.
The prime's dobby now runs that trim on its own, so entries no build used for `MaxUnused` are removed without an operator step.
The trim has no size bound: whatever builds used within that time stays, however large.

## What changes

- A trim is due when none has started yet, a day after the last one started,
  or six hours after it once a landing on this machine has appeared since.
  A landing into any beam on the machine counts, or into the prime.
- `internal/dobbyengine/cachetrim.go` decides when a trim is due and runs it.
  It runs on its own goroutine, so a long walk of the cache holds no tick, and its outcome is one dobby log line at a later tick.
  A failure is also logged at Warn.
- `State.CacheTrim` keeps the last start and the landing mark, so a restarted dobby trims no sooner than due.
  The start is recorded before the trim runs, so a failed trim, or one a dobby's end cut short, waits for the next due time.
- Only the dobby wired with `Deps.TrimBuildCache`, the prime's, trims.
  `internal/beamcli/dobbyprime.go` fills the seam from the hub's gate config scoper through `buildcache.Trim` with `apply` set.
  A scoper with no build cache, no go command, or a go cache reported `off` logs `skipped: <reason>`.
  A cache directory that is missing or holds no README is a failed trim, logged as `build cache trim failed: …` and at Warn.
- The loop's binary check now also waits for a trim in flight, as it does for a teardown, so a re-exec never cuts one short.
- The step runs after the landing count on every tick, whatever hold stands.
  A tick an earlier step failed skips it, and its own error is logged once per episode through `stepFailed`, whose messages now speak of a dobby step rather than an intake or triage step.

## Design decisions

- The landing mark needs landings into any beam, while the dobby's existing `Landings` seam reads only its own runs.
  `battencli.MachineLandings` reads every batten run of the prime whatever its parent, and `Deps.MachineLandings` feeds the mark alone.
  `DobbyLandings` and `MachineLandings` share `landedSlugs`.
- The mark keeps the set of landed slugs it has already weighed, which holds exactly the landings that still exist.
  The first read after a dobby has no landing baseline only records slugs, so old landings do not make a trim due.
- The upkeep gate call moved out of `dobbydeps.go` into the new `dobbyprime.go`, beside the new trim seam,
  and `thisMachineNames` is shared by both landing seams.
- `buildcache` refuses a directory without the go command's README and leaves an entry a build used within `MaxUnused`.
  A build that looked up an entry just before the trim removed it can still fail on the missing file and pass when run again,
  which can now happen with nobody having started a trim.
- No farm trim is added: `farmserve` already bounds and trims its own Go build and module caches
  (`internal/farmserve/trim.go`, which removes the least recently used items down to three quarters of the bound),
  so they do not grow unbounded as `~/.cache/go-build` did.

## Check by hand

- Run a prime dobby against a real `~/.cache/go-build` and read the dobby log for the first `build cache trim:` line.
  Tests cover a due trim running and a recent one skipped; they do not run a trim on a real cache.

## Merge danger

**Door:** one-way
**Blast radius:** dobbyengine
