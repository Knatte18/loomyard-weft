# Expire the records store's archive tags on origin past a retention

The records store's `archive/<slug>/*` tags stay on origin forever, and they hold run records no branch reaches
(181.3 MiB on the records origin, measured 2026-12-11).
This change adds a hub-wide retention past which the prime dobby deletes them.
It replaces the repository rule that no code deletes such a tag on origin:
`PATTERN-pair-remote` and its `PATTERN.md` line now let housekeeping expire them,
and `PATTERN-fabric-boundary` now treats housekeeping's tag deletes as irreversible,
with a new exception under its destruction chokepoint.
It ships off: `fabric.origin_archive_tag_retention_days` is `0` in `template.yaml`, and nothing here sets a hub's value.

## What changes with the retention on

- The prime dobby runs `ExpireOriginArchiveTags`, which deletes the records store's expired tags on origin, daily.
  No attempt starts while the hub's root is owned by another machine or a hub pause stands.
  An attempt that lists origin ends the UTC day.
  One that cannot, or that a pause or shutdown stops before a batch of deletes, is retried at most hourly that day.
  Each attempt writes a dobby log line, and a changed outcome or a new day's attempt records an `archive-tag-expiry` hub event.
- The records store's compaction, which runs at most daily and only after a pair's removal,
  also drops that machine's local copies of the tags origin expired.
  A machine that removes no pair keeps its copies.
- A clone's existing-hub check no longer counts such a copy as unpushed work.
- `lym report` and the gate report's fixer tally stop reading an expired run once the reading machine holds no local copy.
- `CleanupRemoteWarp` keeps, rather than sweeps, a leftover code branch whose slug has no records branch
  and whose archive tags have all expired.

The code store's tags and the `archive-owner/` tags are never deleted on origin.

## Design decisions

- **Age** is the committer date of the commit a tag names, that is the run's last record commit, not the archive time.
  A pair idle past the retention can lose its records at the first attempt after teardown deletes its origin branch.
- **What is kept:** a tag dated at or after the cut, one whose date cannot be read, one whose slug does not parse,
  and every tag of a slug with a records branch on origin.
  That branch match is a suffix match under any branch prefix, so it can keep more than it must.
  An origin that cannot be listed deletes nothing.
- **Deleting** goes through `gitrepo`'s new `DeleteRemoteTagsLeased`: each tag is leased on the ref as it was read
  (the tag object for an annotated tag), and a refused tag fails no other.
  No teardown lock is taken, since that lock is local to one machine.
- **One deleter** while a root owner is recorded.
  With none recorded, every machine's prime dobby may attempt, and the leases settle the race.
- **Local copies** are also kept for the pair being removed, for a slug with a pending teardown or a held teardown lock,
  and for every tag when origin cannot be read.
  One loss remains possible: the pending-teardown write fails, its child dies before pushing the tag,
  and origin has no records branch of the slug.
- **Pushed-back tags:** the paths that push local tags origin lacks are unchanged,
  so a stale copy can reappear on origin until the next daily attempt.
- **Destructive guard:** the new delete call is banned in every `internal/fabricengine` file, whole-file allowlisted ones
  included, and a token-scoped exemption admits it in `housekeeping.go` alone.
- **Push round:** one git push now carries at most 64 refs, for every caller and whatever the retention is.

On GitHub, the objects a deleted tag leaves unreachable stay stored until GitHub's own garbage collection.

## Tests added

- Selection rules in `fabriccore`, the retention key's reading and the daily job.
- A flow over both hub layouts, in which a tag moved on origin is kept and counted as refused.
- The existing-hub work count, the per-ref leased delete in `gitrepo` and the guard's token-scoped exemption.

## To check by hand

- Archive commit fetches and command-line length:
  the expiry's by-SHA fetch in `dateOriginArchiveTags` (`internal/fabricengine/housekeeping.go`) is batched.
  `RecordsArchiveTags` (`internal/fabricengine/snapshotrecords.go`), which this change leaves alone,
  still names every missing commit in one fetch.
- The door and blast radius below: the default deletes nothing, but turning the retention on deletes records for good,
  and the push round cap takes effect on merge.

## Merge danger

**Door:** one-way
**Blast radius:** hub
