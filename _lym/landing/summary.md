# Compact the hub stores daily and expire old local archive tags

The hub's code store and records store had gone months with almost no compaction.
Store housekeeping after a pair's removal skipped its `git gc --auto` whenever another pair had a live session, which is nearly always.
Each local `archive/` tag also kept its task's objects reachable, so even a gc that ran freed little.

## What changes

After a successful pair removal, `housekeepStores` now gives each store a daily compaction,
at most once a day per store, with the last run recorded as a JSON record per store under the hub's board-level `.lym/housekeeping/`.

1. **Archive tag expiry.** Each local `archive/` tag dated before the retention cut is deleted,
   but only when origin holds the same tag at the same commit.
   The retention is the new machine key `fabric.archive_tag_retention_days`, 30 by default, floored to one day.
   An archive tag is lightweight and has no date of its own, so its date is the committer time of the commit it names.
   Origin is listed only when some tag is past retention; an origin that cannot be read keeps every tag.
   The delete is `git update-ref -d <tag> <expected commit>`, so git refuses a tag that moved since it was read.
   Origin's copy is never touched, so an older task's tips stay fetchable.
2. **Repack.** With no other pair live, the store gets a full `git gc` that prunes unreachable objects older than a day,
   keeping `gc.worktreePruneExpire=never`.
   While another pair is live, or the live-session probe fails, it gets `git repack -d --geometric=2 --write-midx`.
   That repack rolls loose objects and small packs into larger packs and deletes no object, so concurrent git work loses nothing.

Between two daily runs, the existing `git gc --auto` still runs while no other pair is live.
Every step stays best-effort: a failure is logged and never fails the removal.

The rules sit in `internal/fabriccore/housekeeping.go`:
`CompactionDue`, `ExpiredArchiveTags` and `DroppableArchiveTags`.
`internal/fabricengine/housekeeping.go` reads the tags, the record and origin, and runs git.
The fabric boundary background and both package docs describe the new behaviour.

## Design decisions

- **The deletion lives in `housekeeping.go`, not `destroy.go`.**
  A local archive tag that origin holds at the same commit loses nothing when it goes, so it is no destructive primitive.
  `destroy.go` is also over the file-length cap and may only shrink.
- **The retention is a machine key.** Local tags are each machine's own, so each machine may keep its own retention.
- **The full gc replaces `gc --auto` on the daily run when the hub is idle.**
  `gc --auto` rarely triggers once a geometric repack has packed the loose objects,
  so without it the objects of expired tags would never be pruned.
- **Store figures.** Before this change, the code store held 3 793 loose objects (29.09 MiB) and 97 210 packed objects in 12 packs (115.56 MiB).
  It also held 6 archive tags, 1 past 30 days.
  The records store held 9 042 loose objects (100.29 MiB) and 868 133 packed objects in 16 packs (309.01 MiB).
  It held 1 938 archive tags, 828 past 30 days.
  The after figures need the first compaction by an installed build that holds this change, so they are not in this description.

## Tests

- `TestCompactionDue` and `TestExpiredAndDroppableArchiveTags` in `internal/fabriccore` cover the daily cut, a clock set back, the retention cut with a tag exactly at it,
  and the origin check: a tag origin lacks, or holds at another commit, stays.
- `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/WithRemote` now removes a pair under another pair's live session.
  It asserts that an expired tag origin holds is deleted locally and kept on origin,
  that an expired tag origin lacks and the removal's own fresh tag stay,
  and that the geometric repack wrote a multi-pack index with `git fsck --connectivity-only` clean in both stores.
- The config registry test lists the new machine key.

## Merge danger

**Door:** one-way
**Blast radius:** fabric
