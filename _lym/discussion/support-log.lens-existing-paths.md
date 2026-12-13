```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the code paths that already touch the state D1–D6 introduce or change, and checked whether each decision survives them.

**Findings**

1. **MEDIUM — D3, D5: the teardown lock is machine-local, but the record treats it as hub-wide protection.**
   - `fabriclayout.TeardownLockPath` puts the lock at `HubScratchDir(hub)/<TeardownLockDirName>/<slug>.lock`. The tool call I made found nothing that lets another machine's lock be seen.
   - D3 runs on the root owner machine. A teardown child on another machine (a pair whose owner machine is elsewhere) holds only its own machine's lock, so D3's one-try lock never sees it.
   - The protection that does work across machines is the origin-branch clause. It has a read-order gap:
     - D3 reads origin's records branches and finds no branch for the slug.
     - The other machine's child pushes the branch and then the tag, which is dated by an idle pair's old commit.
     - D3 lists tags, sees the new tag and deletes it with a lease on that same SHA.
     - The child's coverage read on origin then finds no tag. Its origin branch delete is refused, or it deletes on a coverage read taken before D3's delete.
   - Fix: say the lock guards this machine only. Have D3 read tags first and branches after, then re-check the slug's origin branch absence under the lock just before its batched delete.

2. **LOW — D5: the slug-lock check is partly redundant, but it holds.** `housekeepStores` runs at `runners.go`'s `SeamPairHandOver` before `finishTeardownHold`, while the removal still holds its slug's lock. D5's exclusion of the removed slug matches that. A pusher of a live pair holds the lock shared (`TryAcquireReadLock` in the detached push), so D5's exclusive try also fails for a pushing slug. Survives.

3. **LOW — D3: each lock attempt can leave a lock file.**
   - `lockPairTeardown` calls `ensureTeardownLockDir` and creates `<slug>.lock` for every slug it tries.
   - The first run tries over a thousand long-gone slugs. On the root machine, D3 leaves a lock file per slug in hub scratch, plus a `KindFileWritten` mutation each.
   - I found no reader that lists that directory, so nothing breaks. The record should still say these files are left, or take the lock only for a slug whose lock file already exists. A slug with no lock file has no teardown running on this machine.

4. **LOW — D6 is incomplete.** `runners.go`'s `SeamPushOwedTags` path, `pushOwedTagsByRule`, is another pusher of tags origin lacks. D6 names only the teardown child and `CleanupRemoteWarp`. The behaviour is the same and the next attempt re-expires, so it survives, but the "such as" list should not read as the whole set.

5. **LOW — Open risks, reports: a newer run of a reused slug can read further back.** `reportengine`'s batten source starts after the slug's previous tag. Once D3 expires an older tag of a reused slug, a newer run's walk falls back to "a week before the seed stamp". It now reads further back but is still bounded, so it survives. The record's report risk covers only runs dropping out of reports.

**Paths traced**

- **D1, hub-wide key:**
  - `configengine.warnUnknownKeys` only warns about an unknown key, so an older lym on another machine reading the new key survives.
  - `fabricengine/config.go`'s category table survives.
- **D2, dobby state:** the new field sits beside `BoltSquash` in the tolerant `dobbyengine` state, and an older binary ignores it. The `Owner`/`PauseCovers` gating reuses `squashBoard`'s. Survives.
- **D3, the delete:**
  - Add's leftover replace (`remoteleftover.go`): survives, because a slug that still has an origin branch keeps its tags.
  - The teardown child's coverage check: breaks only in the cross-machine race in finding 1.
  - `CleanupRemoteWarp`'s managed check: reads fewer slugs as managed, an open risk the record already states. Survives.
  - `RecordsArchiveTags` (reports): reads right.
  - `battencli` way-forward text: unaffected.
- **D4:** `gitrepo` push round and remote-refs lock. Survives.
- **D5:**
  - `compactStore` / `dropExpiredArchiveTags` run only on daily compaction kinds and inside Remove. Survives.
  - Fetch auto-follow does not bring back tags no branch reaches, and a one-repository fetch brings nothing back once origin dropped the tag. Survives.
- **D6:** teardown child, `CleanupRemoteWarp`, `pushOwedTagsByRule`. All survive and are re-expired the next day.

**Tool calls**

- Read `teardownlock.go` lines 100–200 and grepped `housekeepStores`/`lockPairTeardown` callers: my context lacked the lock's read/write semantics and the call sites.
- Grepped `TeardownLockPath` and its directory, and their readers: I needed to know whether the lock is machine-local and whether anything lists the lock files.
- Grepped `configengine` unknown-key handling and read `runners.go` lines 655–680: I needed how an older lym treats the new key, and whether a removal's lock is held while housekeeping runs.
