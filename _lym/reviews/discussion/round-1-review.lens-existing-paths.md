```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced every path that writes or reads the state D1 to D6 add or change.

**Paths traced, per decision**

- **D1, origin retention key.** `ConfigSpec` categories (`internal/fabricengine/config.go:140`): survives. The key sits beside `BoltSquashKey` as cross-pair, and `ArchiveTagRetentionKey` stays a machine key.
- **D2, dobby state field.** `UpdateState` and `ReadState` (`internal/dobbyengine/state.go:220,260`): survives. Every writer mutates one field in place, and none resets the whole `State`.
- **D2, binary check.** `internal/dobbyengine/loop.go:830` lists `d.teardown`, `d.cacheTrim` and `d.boltSquash` by name: survives only because D2 already asks for the new in-flight channel to be added there.
- **D3, one-repository namespace.** The records store's `refs/lym/tags/` (`internal/fabricengine/recordslayout.go:23`) against the code store's `refs/lym/code-tags/` (`internal/fabricengine/archive.go:64`): survives. A listing under `refs/lym/tags/archive/*` cannot reach the code store's tags.
- **D3, `Add`'s leftover replace.** It reads `remoteArchiveTags` (`internal/fabricengine/remoteleftover.go:237`): survives, because of the branch rule.
- **D3, `CleanupRemoteWarp`'s tag listing** (`internal/fabricengine/cleanupremotewarp.go:101`): survives. The record's Constraints line covers it.
- **D3 and D5, fetches.** `gitrepo.Repo.Fetch` with `--prune` (`internal/gitrepo/pull.go:55-90`) prunes only refspecs whose destination is under `refs/remotes/`, so no fetch deletes or restores a local archive tag: survives.
- **D5, the removal's own compaction.** `SeamPairHandOver` (`internal/fabricengine/runners.go:665-671`) runs `housekeepStores` before `finishTeardownHold` writes the pending record: survives, through D5's keep for the slug being removed.
- **D5, pending-record writers and clearers.**
  - `childHold.finish` (`internal/fabricengine/remoteteardown.go:485`), `keepFailedTeardown` (`internal/fabricengine/pendingteardown.go:37`), `RunTeardownChild` (`internal/fabricengine/remoteteardown.go:614`) and the settle rule's `ActionPendingClear` (`internal/fabriccore/teardownjob.go:244`, which runs after the owed tags are pushed): survive.
- **D5, `RemoveLocal`.** It takes an in-process hold and writes no record (`internal/fabricengine/remove.go:97,132`): survives. Its tag is kept while origin holds the records branch, and the handover's `archive-owner/` tags hold the tips after that.
- **D5, `PendingTeardowns` and the readers of `pendingTeardownRecords`** (`internal/fabriccli/fabric.go:772`, `internal/fabricengine/clone.go:491`, `internal/battencli/cancelcmd.go:326`): survive, since D5 neither writes nor removes a record.
- **D5, clone's existing-hub work count.** `countCommitsOriginLacks` and `tagsOriginLacksByTree` (`internal/fabricengine/clone.go:597,665-714`): **breaks**. See finding 1.
- **D5 and Constraints, `RecordsArchiveTags` (`lym report`)** (`internal/fabricengine/snapshotrecords.go:209-282`): **misreads**. See finding 2.
- **D6, pushes of tags origin lacks.** The owed-tag push (`internal/fabriccore/teardownchild.go:119`), `CleanupRemoteWarp` and the settle push: survive, as D6 states.

**Findings**

1. **MEDIUM, design. Location: `_lym/discussion/decision-record.md`, D5.** Copies of tags origin has expired read as unpushed work and block a clone over the existing hub.
   - Evidence: `internal/fabricengine/clone.go:597` and `:665-714`. `countCommitsOriginLacks` counts commits that a local tag reaches and origin lacks. `tagsOriginLacksByTree` counts any local tag origin holds under no tag of the same name and tree.
   - That count feeds `HubWork`, and `ExistingHubRefusal` refuses on it (`internal/fabriccore/cloneflow.go:244`, `internal/fabriccore/clonerules.go:62,94`).
   - Once D3 deletes a tag on origin, every machine's local copy counts as work until D5 drops it. D5 drops it only at a removal's daily compaction, and the record itself says "A machine that removes no pair runs no compaction, so its copies stay until its next removal."
   - On such a machine, the existing-hub refusal names old run records that the expiry meant to discard. The record says nothing of this path.
   - Fix: D5 states the hub-work count's rule for an `archive/` tag past the origin retention that origin lacks. Either count it as no work, by the same keep conditions as D5 (no pending-teardown record, no origin records branch), or state the refusal and its way forward.

2. **LOW, consistency. Location: `_lym/discussion/decision-record.md`, Constraints and the `internal/reportengine/doc.go` Review bullet.** "A run whose tag is expired leaves `lym report`" is false on a machine that still holds the local copy.
   - Evidence: `internal/fabricengine/snapshotrecords.go:209-228`. `RecordsArchiveTags` lists the local tags first, so a run whose origin tag expired still reports on every machine whose copy D5 has not yet dropped.
   - D5's own rationale says that copy can stay until the machine's next removal.
   - Fix: the Constraint and the doc.go Review bullet say the run leaves the report once origin expired its tag and this machine's compaction has dropped its copy.

I created no throwaway repository.

Tool calls:
1. Grepped the dobby for the in-flight board-squash channel, and the records namespace and prune refspecs. My context lacked the loop's binary-check site and whether any fetch prunes tags.
2. Read `internal/gitrepo/pull.go:55-100` and `internal/fabricengine/recordslayout.go:10-45`. I needed whether `Fetch`'s prune reaches local tags, and the one-repository namespace.
3. Read `internal/dobbyengine/loop.go:820-840`, grepped for whole-state resets, and grepped for readers of the pending records. My context lacked the writers of the new state field and the readers of the pending records.
4. Grepped for `ActionPendingClear` producers and read `internal/fabricengine/clone.go:480-510`. I needed every path that clears a pending record, and clone's use of the records.
5. Grepped clone and the other packages for readers of archive tags. I was looking for readers of local tags against origin's.
6. Read `internal/fabricengine/clone.go:555-600` and grepped `fabriccore` for what `HubWork` gates. I needed whether the tag count refuses a verb.
