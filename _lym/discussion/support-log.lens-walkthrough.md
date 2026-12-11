```yaml
lens: walkthrough
outcome: reported
```

I walked all nine decisions and found two MEDIUM problems on the realign path and the publish path, plus three LOW points. The fold rule, the tree checks and the leased publish otherwise hold.

**Findings**

1. **MEDIUM — D6, and the D6 bound:** after the first squash, the trailer check no longer tells a squash apart from any other rewrite.
   - Case: day 1 writes a `Lym-Bolt-Squash: baseline` commit. Under D2 that commit stays at the root of origin's chain on every later day.
   - From then on, "origin's chain holds a commit carrying the D2 trailer" is true for every origin history, including a rewrite that has nothing to do with the squash.
   - So the bound "a rewrite of origin without the trailer is never realigned" only protects hubs that never squashed. The gate needs something sharper, for example a folded day or baseline that the old tip's chain does not hold, or a check that the new chain carries the old tip's tree.

2. **MEDIUM — D6:** nothing in the record produces the "origin tip this Bolt last held before the rewrite".
   - Case: the board's `+refs/...` fetch refspec overwrites the tracking ref. `ReconcileOrigin`, the pusher's check and the dobby catch-up all fetch before the Bolt pull rule runs, so the rule's snapshot only shows the new tip.
   - The only other source is the tracking ref's reflog. If this Bolt fetched on day 1, failed to realign (say a replay conflict), and fetched again after day 2's squash, the reflog's `@{1}` is the day-1 rewritten tip. The local branch does not descend from that, so the Bolt skips as diverged on every later pull.
   - The record should name where the old tip is read, for example the newest tracking-ref reflog entry the local head descends from. It should also say that D7 on this machine must not expire that entry before the realign.
   - Related: today's replay picks its local commits with `CommitsNotIn` against upstream. Against a rewritten upstream that returns the whole old history, so D6 changes how the commit list is chosen, not just the verdict. The record says "through the existing Bolt replayers" without saying that.

3. **MEDIUM — D5, steps 1 and 2:** the verb holds the board write lock and the board push lock, then calls the existing Bolt push, which takes those locks itself.
   - Evidence: `internal/fabricengine/pushclassified.go:1039-1048` reads `PushLockPath()` and calls `lock.TryAcquireWriteLock`. `bolt.go:161` takes `BoardPushLockFile`. The rejected-push retry (`replayBoltOntoUpstream`) also commits through `acquireWriteLock` (`bolt.go:87`).
   - `internal/lock` is a plain file lock and is not reentrant. Step 1 would therefore fail its try-lock or block on itself, whenever the board owes a push.
   - The record should either push what is owed before taking the locks, or say that step 1 uses a push variant that runs under locks already held.

4. **LOW — D4 against D5:** it is unclear when a failed attempt runs again. D4 says "at most once per UTC day" and only gives a same-day retry for a paused hub. D5 says a lease refusal or failed push is "retried at the next attempt". If a refused attempt uses up the day, a hub with a second active machine can miss days, which D2 then folds separately. Because D2 is idempotent, retrying at later ticks until the day's squash lands is safe; the record should say which one applies.

5. **LOW — D4 placement:** `cachetrim.go` is the trim of the machine's build cache (line 1: "the prime dobby's trim of the machine's build cache"), and its state is per machine. The squash is per hub and needs its own once-per-day stamp per hub. "Beside its other daily work" should not be read as reusing the trim's state.

**Walkthrough per decision**

- **D1**, case: this hub's refs. Only `main`, `origin/main` and `origin/HEAD` reach the old commits. Purpose met.
- **D2**, case: first run on 2026-12-11, cutoff 2026-12-04 00:00 UTC, giving one baseline, then one day commit on 12-12; a re-run makes no change. Purpose met. A minor point: the cutoff test should use the commit's effective day, not its raw date, which the prefix rule implies.
- **D3**, case: about 8,000 recent commits re-parented with their tree checks. Purpose met.
- **D4**, case: one machine owning the root with the switch on. Met, apart from the stamp placement in finding 5.
- **D5**, case: the board owes one commit when the squash starts. Fails at step 1, finding 3.
- **D6**, case: a second Bolt with one unpushed commit, a pull after an earlier fetch, and two squash days in a row. Fails, findings 1 and 2.
- **D7**, case: expiring the rewriting machine's reflogs, then a full gc whose cruft prune has a one-day expiry. Met, with reclaim delayed until housekeeping's full gc, as the record's open risk says.
- **D8**, case: a successful squash, then an event-record commit on the new tip. Met.
- **D9**, case: one note filed with the 181.3 MiB figure. Met.

Further tool calls:
- One `grep` of `pushclassified.go`, `coalesce.go`, `bolt.go` and `dobbyengine/cachetrim.go` for lock acquisitions and for whether the trim is per machine or per hub. My context only had the subagent's summary of the lock names, not whether the push path takes them itself, and nothing on what scope `cachetrim.go` runs at.
