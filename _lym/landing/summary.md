# Compact the hub stores daily and expire old local archive tags

The hub's code store and records store had gone months with almost no compaction.
Store housekeeping after a pair's removal skipped its `git gc --auto` whenever another pair had a live session,
which is nearly always.
Each local `archive/` tag also kept its task's objects reachable, so even a gc that ran freed little.

## What changes

After a successful pair removal, `housekeepStores` now gives each store a compaction at most daily per kind,
recording the last repack and the last full gc in a JSON file per store under the hub's board-level `.lym/housekeeping/`.

1. **Archive tag expiry.** Each local `archive/` tag dated before the retention cut is deleted,
   but only when origin holds the same tag at the same commit.
   The retention is the new machine key `fabric.archive_tag_retention_days`, 30 by default, kept between 1 and 36500.
   Origin is listed only when some tag is past retention, with a 30-second bound;
   an origin that cannot be read keeps every tag.
   The delete is `git update-ref -d <tag> <expected commit>`, so git refuses a tag that moved since it was read.
   Origin's copy is never touched, so an older task's tips stay fetchable.
2. **Repack.** With no other pair live, the store gets a full `git gc` that prunes unreachable objects older than a day,
   keeping `gc.worktreePruneExpire=never`.
   While another pair is live, or the live-session probe fails, it gets `git repack -d --geometric=2 --write-midx`.
   That repack rolls loose objects and small packs into larger packs and deletes no object,
   so concurrent git work loses nothing.

The full gc is recorded apart from the repack,
so a geometric repack earlier in the day does not hold off pruning on a later removal that finds the hub idle.
Otherwise, between daily runs, `git gc --auto` still runs while no other pair is live.
Every step stays best-effort: a failure is logged and never fails the removal.

`lym report landed` reads only local archive tags, so it may now miss runs older than the retention.

## Design decisions

- **An archive tag is dated by the commit it names.**
  The tag is lightweight and has no date of its own, so its age is that commit's committer time.
- **The rules sit in `internal/fabriccore/housekeeping.go`:** `StoreCompactionFor`, `ExpiredArchiveTags`
  and `DroppableArchiveTags`.
  `internal/fabricengine/housekeeping.go` reads the tags, the record and origin, and runs git.
- **The tag deletion lives in `housekeeping.go`, not `destroy.go`.**
  A local tag that origin holds at the same commit loses nothing when it goes, so it is no destructive primitive.
  `PATTERN-pair-remote` and `PATTERN-fabric-boundary` now allow this one deletion.
- **The retention is a machine key.** Local tags are each machine's own, so each machine may keep its own retention.
- **An idle hub's daily run is a full gc, not `gc --auto`.**
  `gc --auto` rarely triggers once a geometric repack has packed the loose objects,
  so the objects of expired tags would seldom be pruned.

## Store figures

Measured before this change:

| Store | Loose objects | Packed objects | Packs | Archive tags | Past 30 days |
| --- | --- | --- | --- | --- | --- |
| code | 3 793 (29.09 MiB) | 97 210 (115.56 MiB) | 12 | 6 | 1 |
| records | 9 042 (100.29 MiB) | 868 133 (309.01 MiB) | 16 | 1 938 | 828 |

## To check by hand

- **No after figures yet.**
  The counts and sizes after compaction are missing from this description.
  Take them for both stores once an installed build holding this change has run its first daily compaction.
- **Tag age in `dropExpiredArchiveTags`** (`internal/fabricengine/housekeeping.go`):
  a tag is dated by its commit, not by when the tag was made,
  so a tag newly made on an old commit is expired at once, and is deleted if origin holds it at the same commit.
- **Compaction rules and `PATTERN-fabric-core`** (`internal/fabricengine/housekeeping.go`, `housekeepStores`):
  check that the engine only acts on what `StoreCompactionFor` and `StoreCompaction.RecordedTimes` answer,
  and decides no compaction kind or recorded time itself.

## Tests

- `TestStoreCompactionFor` covers which compaction a store gets and which times it records,
  including the one-day boundary and a record dated in the future.
- `TestExpiredAndDroppableArchiveTags` covers the retention cut, a tag exactly at it,
  and tags origin lacks or holds at another commit.
- `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/WithRemote` removes a pair under another pair's live session.
  It asserts that an expired tag origin holds is deleted locally and kept on origin,
  that an expired tag origin lacks and the removal's own fresh tag stay,
  and that the repack wrote a multi-pack index in the records store,
  with `git fsck --connectivity-only` clean in both stores.
- The `DiscardsAnUnlandedTaskBranchUnderAnArchiveTag` subtest of the same test removes a pair on an idle hub.
  It asserts that the expired tag is dropped, the full gc wrote a commit graph in the records store,
  and fsck is clean in both stores.
- The config registry test lists the new machine key.

## Merge danger

**Door:** one-way
**Blast radius:** hub
