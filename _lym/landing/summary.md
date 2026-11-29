# Gate run logs and the Go build cache get a retention bound

The hub's gate run directory held 14 GB.
Its `.log` outputs made up almost all of it, between 0.3 and 2.6 GB a day, against 114 MB for every `.json` record together.
The existing bound removed both kinds after 14 days, so it never limited the size.
The Go build cache grew to 298 GB, because the go command trims only entries unused for five days.

## What changes

- **Gate run log retention** (`internal/gateslot/runlog.go`).
  A run record (`.json`) is still kept two weeks, the window `lym gate report` reads.
  A run's full output (`.log`) is now kept three days, and only while the newer outputs total at most 4 GiB.
  A log may now go before its record.
  `SweepRunLog` lists, and on apply removes, what falls outside these bounds.
  Every `WriteRunRecord` applies it before writing, as the old prune did.
- **Build cache trim** (new `internal/buildcache`).
  `Trim` looks up the hub's gate scoper in a table keyed by scoper name.
  The `go` row reads the cache directory from `go env GOCACHE` and removes entry files (`<2 hex>/<64 hex>-a|-d`) no build used for `MaxUnused`, one day.
  The go command refreshes an entry's modification time on use, at most hourly, so that time marks the last use.
  The row refuses a directory without the go command's `README`, so a wrong `GOCACHE` removes nothing.
  A scoper with no row, or a host with no `go` on PATH, is reported as skipped rather than failed.
- **`lym cleanup`** (`internal/cleanupcli`).
  The `logs` segment also sweeps the hub's gate run log through `SweepRunLog`.
  A new `buildcache` segment, between `logs` and `temp`, calls `buildcache.Trim` for the scoper in the hub's gate config.
  The segment lists `scoper`, `dir`, `removed_files` and `removed_bytes` rather than paths, since a build cache holds hundreds of thousands of entries.
  Segments now receive the command's context, which bounds the `go env` child.

## Why the Go cache grows

I sampled 300 cache entries of 1–20 MB written in the last 24 hours.
35 of them, about 9% of the sampled bytes, contain a worktree's absolute path, so they come from builds without `-trimpath`.
Gate runs set `-trimpath`, so those entries come from agent sessions' own `go build` and `go vet` checks, and no other worktree can reuse them.
The other 91% are trimmed builds of distinct source trees, which is what many worktrees changing low-level packages cost.
Nothing in the gate's flags or environment prevents sharing between worktrees.
Exporting `GOFLAGS=-trimpath` to agent sessions is filed as the follow-up `agent-builds-trimpath`, since it is a hub config choice rather than a code change.

## Design decisions

- The trim is part of `lym cleanup` rather than the daemon, which the entry allowed.
  Between cleanups the go command's own five-day trim still applies.
- The bounds are named constants, not config keys, because no hub has asked to tune them.
- The trim is keyed by scoper, so the cleanup code never branches on a language and other scopers can add a row later.
- The cleanup package's test main sets `GOCACHE` to an empty directory, so no cleanup test can trim the operator's real cache.

## Tests

- `TestSweepRunLog` covers the size cap keeping the newest logs, the age bounds, untouched non-run files, a dry run listing without removing, and an absent directory.
- `TestWriteRunRecord` now covers the record and log ages applied on write.
- `TestTrimGoCache` (tier 0) covers which cache files a trim counts and removes, the dry run, and the refusal of a directory without the README.
- `TestTrim` (tier 1) runs the real `go env GOCACHE` against a seeded cache, and covers the skip for a scoper with no row.
- The cleanup integration test checks the new segment order, the old gate log listed and then removed while a young one stays, and the `none` scoper skipped.

## Merge danger

**Door:** one-way
**Blast radius:** cleanup

Gate logs and cache entries the new bounds remove cannot be brought back by a revert.
The cache entries are rebuilt on the next build.
