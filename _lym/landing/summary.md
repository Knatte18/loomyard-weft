# Bound the disk use of gate run logs and the Go build cache

Two stores grew without a useful bound.
A hub's gate run directory reached 13 GB of logs and records, and `lym cleanup` listed nothing that removed them.
The Go build cache reached 298 GB, since the go command trims only entries unused for five days.

## Gate run logs

- A run's `.log` output is now kept three days, and within a 4 GiB total, newest first.
- A run's `.json` record is still kept two weeks, which is what reports over the run log read.
  A log can therefore be gone while its record remains.
- Each run record write applies these bounds.
  `lym cleanup`'s `logs` segment runs the same sweep (`gateslot.SweepRunLog`) over the Bolt checkout's gate run log.

## Build cache

`lym cleanup` has a new `buildcache` segment, between `logs` and `temp`, backed by the new `internal/buildcache` package.
It trims the cache of the language `gate.scoper` names.
Only `go` has an implementation; any other scoper is reported as skipped, as is a host with no go command or with `GOCACHE=off`.

- The go trim removes entries in the directory `go env GOCACHE` names that no build used for a day.
  The go command may leave an entry's modification time up to an hour behind its last use,
  so an entry goes only once that time is more than 25 hours old.
- It refuses a directory without the go command's `README`, and removes only entry-named files and directories
  in the two-hex-digit subdirectories.
- The segment reports counts and bytes, not paths.
- `lym cleanup` without `--apply` counts the same entries and removes nothing.
- The cache is trimmed only when `lym cleanup --apply` runs; this change adds no schedule for it.
- A build that looked an entry up just before the trim removed it can fail on the missing file, and passes when run again.

The scoper names are now the constants `gateslot.ScoperGo`, `ScoperNone` and `ScoperDotnet`, replacing the string literals.

## Why the Go cache grows

A sample of 300 cache entries of 1–20 MB, all written in the preceding 24 hours, showed:

- 35 of them, about 9% of the sampled bytes, hold a worktree's absolute path.
  They come from builds without `-trimpath`, such as a direct `go build` or `go vet` in an agent session,
  and no other worktree can reuse them.
- The other 91% of the bytes are trimmed builds of distinct source trees.
- Nothing in the flags or environment of `lym gate test` prevents sharing between worktrees.

This change bounds the cache and leaves the cause as it is.
Exporting `GOFLAGS=-trimpath` to agent sessions is left out, as a choice for each hub's config.

## To check by hand

- Check that `HostWithoutTheGoCommandIsSkipped` in `internal/buildcache/buildcache_integration_test.go`
  covers the skip on a host with no go command in `buildcache.Trim`.
- Check that an applied `sweepRunLog` in `internal/gateslot/runlog.go` returns only the paths that are gone.

## Merge danger

**Door:** one-way
**Blast radius:** machine

The trim deletes from the `GOCACHE` that every Go build of the user shares, whatever the project.
Every run record write (`gateslot.WriteRunRecord`) now applies the new log bounds.
A revert does not bring back deleted run logs, records or cache entries.
Cache entries are rebuilt by later builds; run logs and records are not.
