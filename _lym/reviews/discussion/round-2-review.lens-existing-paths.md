```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the round-2 discussion record. I traced the code paths that already run against each decision and found two LOW findings; every other path traced survives.

**Paths traced, per decision**

- **D1, key read by the D5 compaction and the clone check on every machine:** survives. It is a hub-wide key, so every machine reads the same value. `housekeepStores` reads it once per store loop.
- **D2, dobby state record (new field), re-exec binary check, restart mid-attempt:** survives. `LastAttempt` is written before the verb runs, as in `squashBoard` (dobbyengine/boltsquash.go:142-149). A restart waits out the hourly retry.
- **D2, hub pause during deletes:** survives. `pushInRound` passes `pauserecord.Admit` (pushround.go:102), and D2 counts a pause-stopped attempt as failed.
- **D2, `Owner` seam with no recorded owner:** survives, as the record states it (anchordeps.go:417).
- **D4, push-round cap, as seen by existing round callers:**
  - Survives. Requests past the cap stay queued, and `pushInRound` loops until its request is answered (pushround.go:126-146).
  - A delete refspec has an empty source, so it skips `ResolveSHA` (pushround.go:194).
  - The arrowless `[deleted]` line reads as success, and the `(delete) -&gt; … (stale info)` line reads as refused (pushround.go:264-276). The handler's git 2.53.0 run confirmed both.
- **D4, `--prune` in `Repo.Fetch`:** survives. It prunes only refspecs under `refs/remotes/`, never a local tag (gitrepo/pull.go:52-56), so no fetch removes or re-creates an expired copy.
- **D5, compaction at `SeamPairHandOver` before `finishTeardownHold`:** survives with the lock keep and the stated failed-write bound (runners.go:665-672; remoteteardown.go:485-487).
- **D5, `OwedTagPushes`:** survives. The rule pushes an earlier teardown's tags (teardownchild.go:119-125). Such a teardown ended before its origin branch delete, so the branch keep or the pending record holds the tag.
- **D5, `SettleGonePairTeardown`:** survives. It pushes owed tags before it drops the record (pendingteardown.go:70-75).
- **D5, `pendingTeardownRecords` / `archiveTagPushOf`:** survives. The pending-record keep holds the tag.
- **D5, `CleanupRemoteWarp`:** survives as the Constraints state it. It pushes only a swept slug's tags (cleanupremotewarp.go:25). A slug left with no tag and no records branch is not fabric-managed, so it is neither swept nor pushed back.
- **D5, `RecordsArchiveTags`, `SlugRecordsTags`, lym report and the fixer tally:** survive as the Constraints bullet states. The local tags are listed first, then origin's (snapshotrecords.go:224-243).
- **D5, `dropExpiredArchiveTags` runs for both stores in `compactStore`:** survives. D5 confines the added rule to the records store and leaves today's rule unchanged.
- **D5, foreground origin reads during a removal:** breaks partly. See finding 1.
- **D5, clone existing-hub count in a one-repository hub:** misreads. See finding 2.
- **D6, push-back paths (owed-tag push, `CleanupRemoteWarp`, the teardown child):** survive unchanged, as stated.

**Findings**

1. **LOW, design.**
   - Location: `_lym/discussion/decision-record.md` D5, the sentence on unlistable origins.
   - Summary: D5 adds a listing of origin's records branches to the removal's foreground compaction but gives it no time bound. Today only the archive-tag listing is bounded, by `archiveTagListDeadline` at 30s, so an origin that hangs on the branch listing stalls a pair's removal.
   - Evidence: `internal/fabricengine/housekeeping.go:76-77` and `:203`.

2. **LOW, design.**
   - Location: `_lym/discussion/decision-record.md` D5, the existing-hub check paragraph.
   - Summary: D5's clone rule does not say it reads origin through the records store's namespace, as D3 does. Today's clone check keys origin's tags by stripping only `refs/tags/` and lists branches with no namespace mapping.
     - In a one-repository hub, origin's `refs/lym/...` archive tags and records branches never match by name.
     - So the "origin lacks" test holds for every local tag, and the records-branch keep never fires.
     - A tag whose slug still has a records branch on origin then counts as no work.
     - Impact is small: origin's branch at the tag's tip holds the same commits.
   - Evidence: `internal/fabricengine/clone.go:684-693`, compared with `remoteTagsUnder`'s namespace mapping in `internal/fabricengine/remoteleftover.go:248-270`.

The round is incremental and allows new findings only at BLOCKING on a changed hunk. Both findings are LOW, so the handler may reject them on that rule.

**Tool calls**

1. I grepped `CleanupRemoteWarp`, `pushOwedTagsByRule` and fetch prune flags, because the manifest lacked which tags those paths push and whether a fetch prunes local tags.
2. I read `internal/gitrepo/pull.go` lines 40-100 and the `RefNamespace` tag definition, to see what `--prune` covers in the records store's fetch.
3. I grepped tags in `internal/fabricengine/cleanupremotewarp.go` and the `OwedTagPushes` rule, to learn the scope of their tag pushes.

I created no throwaway repositories.
