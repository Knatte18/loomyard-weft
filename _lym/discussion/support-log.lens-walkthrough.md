```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism end to end on one concrete case.

**Findings**

1. **MEDIUM (D3 with D4): the lock span and the batch disagree.**
   D3 holds each slug's teardown lock "until the slug's deletes are done". D4 sends up to a fixed count of refs per push, across slugs, in the push round.
   - Case: the first run has a backlog of about 1500 old tags over hundreds of slugs.
   - Either every batch's slugs hold their locks together for the whole push, or each slug gets its own push. Per-slug pushes make hundreds of pushes and undo D4's batching.
   - The record names neither. The plan writer would have to pick, and both choices fit what the record says.
   - Evidence: D3's last bullet and D4's first paragraph.
2. **MEDIUM (D3, D5): taking the lock writes a file for every long-gone slug.**
   `lockPairTeardown` calls `ensureTeardownLockDir`, and the lock file it creates outlives the call (`teardownlock.go`, "A lock file this call creates is recorded in rec … since the file outlives the call").
   - Case: a tag of slug `old-x` from 2026-09, whose pair is long removed.
   - Both D3 and D5 create a teardown lock file for `old-x` and leave it there. Across the backlog that is about a thousand leftover lock files in the hub, and D5 adds more on every machine.
   - The mechanism meets its purpose but leaves clutter the record does not mention.
   - Possible fix: skip the lock when no lock file exists, since a teardown in flight would already have created it. Otherwise, state that the files are accepted.
3. **LOW (D5): a smaller origin retention leaves some local copies behind.**
   - Case: origin retention 10 days, local retention 30 days, and a tag 20 days old that origin has already expired.
   - Today's code returns early when `ExpiredArchiveTags` over the *local* retention is empty, so a tag between the two retentions is never looked at, and the local copy stays until it is 30 days old.
   - The record's wording ("past the origin retention") implies a separate cut, but it does not say so. Name the separate cut in D5.
   - Evidence: `dropExpiredArchiveTags` returns early when `expired` is empty.
4. **LOW (Acceptance D1): the cited test may not exist.**
   The record says the clamp and the off value are "covered by the config's existing unit test table". No `_test.go` file in `internal/fabricengine` mentions `ArchiveTagRetention`, so that table may not exist where the record implies.
   - Fix: name a test that adds this case, not an existing table.
5. **LOW (D3): dating by SHA fetch brings old objects back into the local store.**
   - Case: an origin-only tag on the root machine.
   - D3 fetches the commit by SHA to read its date, which brings the expired records' objects into the local store just before the tag is deleted. They become unreachable and wait for the next full gc.
   - It works, but costs a download of exactly the data being expired. Worth one line in the record.

**Walk per decision**

- **D1:** retention 0 → the daily job's switch reads off and no attempt starts. A value of 40000 is lowered to 36500. Purpose met.
- **D2:** first tick of the UTC day on the root owner, retention 120, no pause → the state's last attempt is stamped and the verb runs on a goroutine. A failed outcome is retried after an hour. Purpose met.
- **D3:** an old tag of slug `a` with no origin branch and a free lock → selected. A tag of slug `b` whose origin branch exists → kept. An undatable tag → kept. Purpose met, apart from findings 1 and 2.
- **D4:** a tag moved on origin after the read → the lease is refused, the push round retries it alone, it is refused again, and it is counted. Purpose met. The guard token makes any other caller fail the test.
- **D5:** machine B removes slug `y`. Its records compaction drops a stale copy of `x` that origin expired, while `x`'s lock is free on one try. Taking the lock cannot deadlock, since the attempt never waits. Purpose met, apart from findings 2 and 3.
- **D6:** slug `x` is reused and torn down. The child pushes the stale old tag, so origin holds it again. The next day D3 deletes it on origin, and today's local rule or D5 drops the local copy. Purpose met; the loop is self-healing.

**Tool calls**

- One Bash call. It grepped fabricengine for `housekeepStores` and `lockPairTeardown`, read `lockPairTeardown`'s body, and looked for a config test of `ArchiveTagRetention`. My context did not have the lock helper's body (whether it creates files or waits) or the test files.
