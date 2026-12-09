# Read run reports from origin's archive tags as well as the local ones

Store housekeeping deletes a local `archive/<slug>/*` tag in the records store once it is past `fabric.archive_tag_retention_days` and origin holds it at the same commit.
The run reports and the per-slug fixer tally read only local tags, so every run older than the retention dropped out of them.
They now read origin's archive tags too, and fetch the commits those tags name when the store lacks them.

## What changes

- **`fabricengine.RecordsArchiveTags`** (`internal/fabricengine/snapshotrecords.go`) lists the records store's own archive tags and the ones only origin holds, ordered by committer time, then by name.
  Given slugs, it lists only those slugs' tags.
  It lists origin with one `git ls-remote` in the store's archive namespace, so a one-repository hub reads its tags under `refs/lym/`.
  The commits of the origin-only tags are fetched in one `git fetch --no-tags origin <sha>...` under the remote-refs lock.
  That fetch writes no tag, branch or remote-tracking ref, so the next compaction can prune those objects again.
  A store with no origin lists its own tags alone; a failed listing or fetch is an error.
- **`reportengine.Open`** takes `Sources.Tags` from it, so every report built on a snapshot sees the older runs again.
  The tags are listed before the per-repository readers are built.
- **`readSlugFixers`** (`internal/gatecli/report.go`) takes the tags of the reported slugs from it, so it fetches only what those slugs need.
- The `reportengine` package doc, the `landed` help text and `PATTERN-pair-remote`'s "Archive tags are kept" rule now say what is read.
  The package doc also states the snapshot's one write: the fetch of origin-only commits.

## Design decisions

- **Origin-only commits are fetched by SHA, never kept under a local ref.**
  A local ref would keep the objects reachable and undo the compaction that deleted the tag.
  Unreferenced objects survive a day under the pruning gc, and the fetch runs again for a report after that.
  Most of a run's records objects stay reachable from the records branch's history, so a re-fetch carries only each run's own commits.
- **`--no-tags` on the fetch.**
  On a hub whose records store keeps its tags under plain `refs/tags/`, git would otherwise follow origin's archive tags back into local ones.
- **An unreachable origin fails the report rather than reading local tags alone.**
  This matches `SlugRecordsTags`, and a report never silently drops runs.
- **The merge of local and origin tags is written inline.**
  `fabriccore.OriginOnlyTags` and `RecordsTagOrder` work over `fabriclayout.RecordsTag` with set-aside tags and file contents, which this read does not need.

## To check by hand

- **Report latency.** Every snapshot report now runs one `git ls-remote` and, when origin holds tags the store lacks, one fetch.
  Check that `report landed` and the convergence report stay usable on the live hub.

## Tests

- `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/WithRemote` now also reads the archive tags after the removal's housekeeping, with origin's.
  One tag was dropped locally but kept on origin; a dated commit was tagged on origin alone.
  The slug-filtered read lists both, with their commits and their 2020 commit dates.
  The origin-only commit is fetched, and no local tag is written for it.
- `tagDatedCommit` takes the tree to commit, so the test can make a commit only origin holds.

## Merge danger

**Door:** two-way
**Blast radius:** reports
