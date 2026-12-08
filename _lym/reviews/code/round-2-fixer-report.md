---
dispositions:
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposed sentence ended `so a report covers only the runs whose tag is inside that window`, which overstates the limit: housekeeping drops an expired local tag only when origin holds it at the same commit (fabriccore.DroppableArchiveTags), and the report reads every local tag (internal/reportengine/source.go:77). The sentence now ends `so a report may miss a run whose tag is older than that window`."
---

# Round 2 fixer report

## Changes

- **F11** (`128da9b93`, `d7fa64cde`, `6d23394a9`): `internal/fabriccore/housekeeping.go` now holds the rule that picks a store's compaction kind.
  The kind is `StoreCompaction`, with `CompactionNone`, `CompactionAutoGC`, `CompactionGeometric` and `CompactionFullGC`.
  The rule is `StoreCompactionFor(compacted, pruned, found, othersLive, now)`, and `RecordedTimes()` says which stamp times a success sets.
  `CompactionDue` lost its last outside caller and is now the unexported `compactionDue`.
  `housekeepStores` reads the stamp, switches on the kind and writes the times the core names; it no longer branches on `pruneDue` or `othersLive`.
  `compactStore` now takes `geometric` instead of `othersLive`.
  `TestCompactionDue` became the tier0 table `TestStoreCompactionFor`, which has the rows the review lists plus `CompactedADayAgoLive` to pin the one-day boundary.
  Each row also asserts `RecordedTimes`.
  The `fabriccore` package doc and the change description's rules line now name the new rule.
  - Red-check of `TestStoreCompactionFor`: I dropped the pruned clause from `StoreCompactionFor` and made `RecordedTimes` record a prune for every kind but none.
    6 of 7 rows failed at tier0: `CompactedAnHourAgoIdlePrunedADayAgo` got kind 1 instead of 3, and each other failing row got the wrong recorded times.
    I restored both lines and checked that `git diff` was empty.
  - Gate: tier0 passed on `./internal/fabriccore`, `./internal/fabricengine` and `./internal/reportengine`, and tier1 passed on `./internal/fabricengine`.
- **F12** (`0a50fa084`, `0999669f5`): `internal/reportengine/doc.go`'s `# The run unit` section now says only the records repository's local archive tags are read.
  It says that a local tag older than `fabric.archive_tag_retention_days` may have been deleted, so a report may miss a run whose tag is older than that window.
  This is fixed differently from the proposal, as the frontmatter reason explains.
  No code changed.

`lym loom validate-description` passes after the edit to `_lym/landing/summary.md`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the change description still named `CompactionDue` as one of the rules. Fixed: the line now names `StoreCompactionFor`.
- fix-consistency, LOW: the daily-compaction sentence in `internal/fabriccore/doc.go` still said "when a store is due one". Fixed: it now names the compaction kind and the recorded times.
- fix-proposal, LOW: the proposed F12 sentence overstated the report's scope. Fixed differently: the sentence now says a report may miss such a run.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
