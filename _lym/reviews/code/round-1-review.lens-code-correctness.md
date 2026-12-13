```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes.

**Functions and branches, with the case I ran:**
- `fabriccore.RecordsBranchStems`, branches `["-weft","main","x-weft"]` → `["x"]`. The empty stem is dropped. Correct.
- `slugHasRecordsBranch`, slug `b1` against stem `lean-…-bench-b1` → kept. The suffix match has no boundary, so it keeps more than it needs to, which is the safe direction and matches D3's wording. Correct.
- `OriginArchiveTagsToExpire`:
  - a tag with a zero date is kept.
  - a tag dated exactly at the cut is kept (`!Before`).
  - an unparsable slug is kept.
  - empty origin → nil.
  - Correct.
- `OrphanedArchiveTagCopies`:
  - `OriginRead` false → nil.
  - a tag origin holds at another commit is kept.
  - nil `PendingSlugs` or `LockedSlugs` maps read as false.
  - Correct.
- `ExpireOriginArchiveTags`:
  - no origin → `Listed` true, nil error.
  - `RemoteURL` fails for another reason → `Listed` false.
  - tag listing or branch listing fails → `Listed` false, error returned.
  - nothing to expire → `proceed` is never called and the day ends.
  - `archiveTagNamespaceAt` fails → every chosen tag counts as kept, `Listed` true.
  - `proceed` fails on the second batch → `Stopped`, the remaining tags count as kept, and the first batch's deletes stay counted.
  - Correct.
- `dateOriginArchiveTags`:
  - fetch fails → the missing tags get a zero date and are kept.
  - `Log` fails → that tag alone is kept.
  - Correct on Linux. With very many missing commits on Windows it is wrong; see finding 1.
- Lease value in `ExpireOriginArchiveTags`, tested with an annotated archive tag on origin: `remoteTagsUnder` maps the tag to its peeled commit, so the lease names the commit and not the tag object. The tag is refused every day. See finding 3.
- `DeleteRemoteTagsLeased`:
  - an invalid SHA → `ErrInvalidSHA`, and the tag is never queued.
  - every tag invalid → returns without running a round.
  - a moved tag or a gone tag in a multi-ref push → `pushBatch` rebuilds that ref's stderr from its own `stale info` line → `ErrLeaseRejected`.
  - a tag alone in the 65th-ref push → git's own stderr is used.
  - Correct. The cost is one `git remote get-url` spawn per tag; see finding 4.
- `pushManyInRound`:
  - a single request through `pushInRound` behaves as before.
  - a write failure partway through queuing removes the files already written and fails every request.
  - lock failure → every request fails.
  - one outcome unreadable → that request alone fails.
  - `runPushRound` fails → every unanswered request fails.
  - Correct.
- `runPushRound` split, 65 refs for one URL → pushes of 64 and 1, each answered. Correct.
- `dropExpiredArchiveTags`:
  - retention on, local-expired list empty but some tags past the origin retention → origin is still read.
  - origin unread → nothing is dropped.
  - the two drop lists cannot overlap (one needs origin's copy at the same commit, the other needs origin to lack the name).
  - Correct.
- `archiveCopyKeeps`:
  - branch listing fails → keeps stay unread, so every tag is kept.
  - pending-teardown read fails → same.
  - `teardownLockHeld` on a missing file → false; on a stat error or failed probe → true.
  - Correct. The lock is gofrs `flock(2)`, so a lock held through another descriptor in the same process still conflicts.
- `pendingTeardownSlugs`, missing directory → empty map. Correct.
- `originDiscardedArchiveTags`, cases: prime unresolvable, config unreadable, retention off, store unreadable, listing failure → none discarded each time. Correct.
- `countCommitsOriginLacks`:
  - discarded names have the form `refs/tags/archive/…` on both layouts, because the local store is never namespaced.
  - `ListRemote` fails → the first count, discarded tags included, is returned.
  - Correct.
- `housekeepStores`, code store → `originOn` stays false. Correct.
- `Config.OriginArchiveTagRetention` at 0, -5 and 36501 behaves as specified. Correct.
- `daemon.expireArchiveTags`:
  - `Enabled` errors or reads off → no attempt.
  - root owned elsewhere → no attempt.
  - hub paused → no attempt.
  - start-state write fails → no attempt.
  - an attempt already in flight and unfinished → returns nil.
  - Correct.
- `proceedWithArchiveTagDeletes`:
  - context cancelled → the context's error.
  - pause read fails → wrapped error.
  - paused → error.
  - Correct.
- `finishArchiveTagExpiry`:
  - `Listed` with a non-nil error (namespace failure) → "listed" and the day ends, as D2 asks.
  - `Stopped` → "failed".
  - state write fails → event recorded, then the error is returned.
  - Correct.
- `hubArchiveTagExpiry.Expire`:
  - retention turned off since `Enabled` → listed and empty; the day ends.
  - config error → not listed; retried within the hour.
  - Correct.
- `destructiveGuardFailures`:
  - allowlisted file holding a token that is always scanned → fails.
  - `housekeeping.go` holding the delete token → passes.
  - `housekeeping.go` holding `os.Remove(` → fails.
  - Correct.

**Findings:**

1. **MEDIUM, design.** `internal/fabricengine/housekeeping.go`, `dateOriginArchiveTags`, the `FetchWithArgs` call.
   - Every commit the store lacks goes on one `git fetch` command line. Origin holds 2142 archive tags today, from `ls-remote` of the hub's records origin. Each commit adds about 41 characters, so a store lacking more than about 780 of them goes past Windows' 32,767-character limit.
   - The spawn then fails and every origin-only tag stays undated and kept. The attempt still counts as listed and ends the day, so on a Windows root owner, or any Windows machine attempting while no root owner is recorded, those tags are never expired. Nothing reports it except a warning and a "kept" count.
   - D4 caps the push command line for exactly this reason; the fetch has no such cap.
   - Fix: fetch the missing commits in chunks of a bounded count, and keep the per-chunk failure isolation D3 asks for.

2. **LOW, design.** `internal/gitrepo/pushround.go`, `pushBatch`.
   - A multi-ref push that exits non-zero but still shows a `!` line for at least one ref answers every ref without a line as success.
   - For a leased delete, git prints no ` -&gt; ` line for a deletion that happened, so a ref that was never sent, for example after a connection drop partway through a 64-ref push, is counted as `Deleted`.
   - Origin keeps the tag and the next day retries, so no data is lost; only the daily counts and the event are wrong.
   - Evidence: `pushround.go` `pushBatch`, the `!shown` case.

3. **LOW, design.** `internal/fabricengine/remoteleftover.go`, `remoteTagsUnder` (prefers the peeled value), feeding the leases built in `housekeeping.go`'s `ExpireOriginArchiveTags`.
   - For an annotated `archive/` tag on origin, the lease expects the peeled commit while origin's ref holds the tag object. Git refuses it as `stale info`, so the tag is counted as refused on every attempt and never expired.
   - lym writes only lightweight tags, so only a hand-made tag is affected.
   - Fix: lease on the unpeeled SHA.

4. **LOW, design.** `internal/gitrepo/tagdelete.go`, `DeleteRemoteTagsLeased` calling `resolvePushDestination` per tag.
   - Each call spawns `git remote get-url --push` (`pushdestination.go`, the `runChecked("remote","get-url",...)` path), so the first expiry of about 2000 tags spawns about 2000 git processes before any push.
   - Every tag in the call resolves the same destination, so it can be resolved once per call.

No throwaway repositories created.

Tool calls:
1. Read `fabriccore.ExpiredArchiveTags` and the peeling in `gitrepo.TagRefs`, to check the at-cut and zero-date cases and how a local annotated tag is mapped. The manifest held neither function's body.
