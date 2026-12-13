```yaml
lens: code-scope
outcome: reported
```

My task was the code-scope lens: trace each change in the diff to the decision it builds, and each decision to the changes that build it.

**Answer key: the decision record alone.** There is no plan. The record holds no `Added after Discussion` entries and no `## Rulings`.

**Goal points (board entry under `## Goal`)**
- **G1:** Expire the records store's `archive/&lt;slug&gt;/*` tags on origin once they are past a hub-wide retention.
- **G2:** `PATTERN-pair-remote`'s rule that origin keeps every such tag changes.

**Per change**
1. **Config key.** The new key, the `OriginArchiveTagRetention` reader, the cross-pair category and its tier-0 test (`config.go`, `config_test.go`, the new line in `template.yaml`) trace to G1. That is the hub-wide retention.
2. **Selection rules in `fabriccore`.** `OriginArchiveTagsToExpire`, `RecordsBranchStems`, `slugHasRecordsBranch` and their tests trace to G1. They decide which tags are past the retention.
3. **Delete operation in `gitrepo`.** `DeleteRemoteTagsLeased` (`tagdelete.go`), its integration test, the `export_test` constant and the `doc.go` bullets trace to G1. This is the delete on origin.
4. **Push-round changes in `gitrepo`.** The `pushManyInRound` refactor, the `maxRefsPerPush` split in `runPushRound` and the `pushround.go` header are forced by change 3.
   - One call queues many leased deletes, and other callers may queue refs into the same round.
   - So a single push's command line is bounded only by a round-level cap.
   - `pushInRound` keeps its signature for existing callers.
5. **The verb in `fabricengine`.** `ExpireOriginArchiveTags`, `dateOriginArchiveTags`, `originRecordsBranchStems`, `OriginArchiveTagExpiry`, the batch constant and its test export trace to G1.
6. **Daily job.** `dobbyengine/archivetagexpiry.go`, its test, the `State.ArchiveTagExpiry` field, the `Deps` and `daemon` fields, the tick step and the re-exec wait in `loop.go`, the `dobbyengine` doc, the `hubevents.KindArchiveTagExpiry` kind, and the `beamcli` wiring (`hubArchiveTagExpiry`, the `dobbydeps.go` line, the `dobbyprime.go` header) trace to G1. G1's "once past a retention" needs something to run the expiry repeatedly.
7. **Local copies.** The `archiveTagDrop` struct, the added rule in `dropExpiredArchiveTags`, `localArchiveTagCopies`, `archiveCopyKeeps`, `teardownLockHeld`, `pendingTeardownSlugs`, `OrphanedArchiveTagCopies` and `ArchiveTagKeeps`, with the `recordsStoreName` constant and their tests, are forced by G1.
   - Today a local copy is dropped only while origin holds it, so once origin expires a tag, local copies would stay for good.
   - The unchanged pushes of tags origin lacks would then put stale copies back on origin, undoing G1. Those pushes are `CleanupRemoteWarp`, the teardown child's push and the owed-tag push.
8. **Clone existing-hub check.** `originDiscardedArchiveTags`, plus the `discarded` parameter through `storeWorkOriginLacks` and `countCommitsOriginLacks`, and its tier-1 test are forced by G1. Without them, a reset clone would be refused over local tags whose records origin has expired.
9. **Destructive guard.** The new banned token, the always-scanned tokens, the token-scoped exemption, `destructiveGuardFailures` and its test are forced by G1. `PATTERN-fabric-boundary` keeps destructive primitives out of `fabricengine`, so the new delete needs an audited admission.
10. **`PATTERN-pair-remote`.** The `PATTERN.md` line and the rewritten section of `pattern/PATTERN-pair-remote.md` trace to G2 and match the declared text.
11. **Other docs.** `pattern/PATTERN-fabric-boundary.md`, the `fabricengine` `doc.go` and `housekeeping.go` headers, the `reportengine` `doc.go`, and the `template.yaml` comment on `archive_tag_retention_days` are forced: changes 5, 7 and 9 make the old text stale.
12. **Test helpers.** `newBroadOneRepoHub` in `broadrig_test.go`, the call swapped in `broadsquash_test.go`, and the inlined `seedFabricConfig` are forced by the new broad test.
    - Commit `37746539` gives the reason: "keep the engine tests within the builder call cap".
    - They change no assertion of the squash test.
13. **`dobbydeps.go` single-line merge.** Forced by `PATTERN-file-length`. Commit `10990008` gives the reason; the file stands at its ratchet entry.

**Per goal point**
- **G1:** built by changes 1, 2, 3, 5 and 6, with 4, 7, 8, 9, 11, 12 and 13 forced by them.
- **G2:** built by change 10.

**Out-of-scope checks** (from the entry's limits and the record's Out list, checked against the diff):
- The code store's tags are untouched: `originOn` is set only for the records store (`internal/fabricengine/housekeeping.go`, in `housekeepStores`).
- `archive-owner/` tags are not matched, because the listing prefix is `archive/`.
- The diff does not turn the retention on: the template ships `0`.

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and both goal points are built. No commit in the range carries a `Pattern-Departure:` trailer.

Tool calls:
1. A grep of `internal/testkit` and `cmd/lym` for a builder-call cap guard, plus a grep of the range's commit messages for trailers. My context did not show the cap that commit `37746539` cites, nor whether any trailers exist. The grep found neither, so change 12 rests on the commit message alone.

No throwaway repositories were created.
