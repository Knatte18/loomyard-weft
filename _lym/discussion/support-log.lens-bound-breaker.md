```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked each claim and bound in the decision record and found four claims broken.

**Findings**

1. **MEDIUM**, D5: the teardown lock does not keep a tag whose teardown child died before pushing it.
   - Counterexample: a child exits before its first remote step, or fails partway. It leaves a pending-teardown record (`internal/fabricengine/pendingteardown.go`, written through `writePendingTeardown`/`UpdateJSON`, listed by `PendingTeardowns`) and releases its lock.
   - D5's try-lock then succeeds. If the tag is dated by an old commit (an idle pair), past retention, and origin lacks it, D5 drops it before the re-run pushes it.
   - If origin never received the records branch tip, that tag was the only copy.
   - So the rationale "the lock keeps a tag a teardown's detached child is still to push" is false for pending teardowns.
   - Fix: D5 (and D3 on the root machine) also keeps every tag of a slug that has a pending-teardown record.
2. **MEDIUM**, D3 bounds and rationale: the teardown lock is machine-local (`fabriclayout.TeardownLockPath(l.HubPath, slug)`, a file lock under the hub).
   - The root machine's try-lock does not see a teardown running on another machine that owns the run.
   - Counterexample: machine B tears down idle pair X, whose tip commit is 60 days old under a 30-day retention. B's child pushes `archive/X/<sha>`, checks that origin's tags cover the tip, then deletes the origin branch with a lease. Machine A's daily attempt lists after B's push. If A's branch read comes after B's delete, A deletes the tag within a day of teardown.
   - The data is past retention by D3's own definition, so nothing is lost beyond the policy. But the record's claim that the lock keeps "every tag a live teardown … may still need" holds only on the root machine. The record should say so.
3. **LOW**, D3: dating origin-only tags by fetching their commits by SHA has a large first-run cost.
   - On a machine whose local store lacks the commits, the first attempt downloads up to the whole backlog (the 181 MiB the task wants gone) just to read dates.
   - The record never states this first-run download.
4. **LOW**, D4: the record says the guard turns `PATTERN-pair-remote`'s review-only rule into a test, but the guard only partly enforces the rule.
   - `destructiveGuardScanPackages` holds only `internal/fabricengine`, so a call of the new gitrepo operation from any other package passes the guard.
   - Only `PATTERN-fabric-boundary`, held by review alone, forbids such a call.
5. **LOW**, D4: the batch bound does not cover the whole push.
   - The delete joins the repository's push round, and `PATTERN-pair-remote` says one git push carries every ref queued for that remote.
   - The fixed per-push cap must count refs other callers queued, or the Windows command-line bound does not hold.
6. **LOW**, Constraints: the claim that D5 cleans every machine's local store fails for some machines.
   - D5 runs only in a pair removal's daily compaction (`runners.go`, `SeamPairHandOver` calling `housekeepStores`).
   - A machine that removes no pair never drops its copies. Until it does, D6's push-back can bring those copies back to origin.

**Claims attacked**

- D1, cap at 36500 and off at 0: held. Negative values are implied off but not stated (trivial).
- D2, one deleter per hub through the root-owner check and the pause gate: held.
- D3, lock keeps a live teardown's tags: broken across machines (finding 2) and for pending teardowns (finding 1).
- D3, origin-branch skip keeps `Add`'s replace coverage: held.
- D3, an unreadable origin deletes nothing: held.
- D3, dating through a by-SHA fetch: held, but costly (finding 3).
- D4, the lease refuses a moved tag: held, since git-push's lease applies to any ref.
- D4, batch bound: weak (finding 5).
- D4, guard turns the rule into a test: partial (finding 4).
- D5, the excluded slug is safe during Remove: held. The child takes the lock in `spawnTeardownHold` before it answers, so there is no hand-off gap.
- D5, lock keeps the child's tag: broken (finding 1).
- D6, resurrection heals itself: held, given daily attempts. Finding 6 widens it.
- Constraint, two-repository clones do not fetch archive tags by auto-follow: held, consistent with the entry's statement that no branch reaches the tagged history.
- Constraint, `housekeeping.go` under the file-length cap: held.

**Tool calls**

- Read `teardownlock.go` lines 100–200: the context lacked the teardown lock's semantics and scope (machine-local file lock, try mode).
- Grepped `remoteteardown.go`, `remove.go` and `runners.go`: to find how a child takes the lock and where `housekeepStores` is called.
- Read `remoteteardown.go` holdTeardown/spawn spans and `runners.go` lines 650–680: to check the lock hand-off for a gap and the housekeeping call order.
- Grepped `pendingteardown.go`: to confirm a production writer of pending-teardown records exists for a child that died.
