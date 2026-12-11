```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked the bounds, guards and claims about existing code in the decision record and support log.

**Findings**

1. **BLOCKING — D6, "The pull, the Bolt push's retry and the origin reconcile reach the same rule".** The claim is false. `internal/fabricengine/bolt.go:313` runs `fabriccore.BoltPullRule` for `Bolt.Pull` only. `ReconcileOrigin` judges the Bolt through `fabriccore.JudgeBranch` (`originreconcile.go:359`). For any non-code repo that is neither behind nor ahead, `JudgeBranch` returns `BranchNeedsReplay` (`originjudge.go`, the `facts.Repo != fabriclayout.RepoCode` case), and the replay mover in `originreconcilemoves.go` acts on it. The push retry goes through `retryBoltPush`/`replayBoltOntoUpstream` in `pushclassified.go`.
   - Counterexample: on a second machine, a pair pusher's pre-push `ReconcileOrigin` meets the rewritten board branch before any `Bolt.Pull` does. It takes the old merge-base replay path, which D6 never touched.
   - The record must name all three judges, or route them through one verdict.

2. **MEDIUM — D6, "descends from the origin tip this Bolt last held before the rewrite".** The record never says where that tip is read. The fetch refspec is forced, and `ReconcileOrigin` forces the tracking ref on a rewrite.
   - Counterexample: a pusher's reconcile or any fetch moves `origin/main` to the new tip first. The later realign then reads "last held" as the new tip. Local does not descend from it, so the Bolt falls to `BoltSkipDiverged` and stays stuck.
   - The source has to be stated: the tracking ref's reflog, or a tip recorded before the fetch. D7's reflog expiry must not run before every judge has read it.

3. **MEDIUM — D6, the trailer gate.** Once the first squash lands, origin's chain carries a `Lym-Bolt-Squash` trailer forever, so the gate only bounds the first rewrite.
   - Counterexample: someone force-pushes origin back to yesterday's squashed tip, which has the trailer. A Bolt whose head descends from its last-held tip realigns silently onto it. The day's commits from every other machine vanish from origin, with no diverged alarm.
   - A stronger gate: origin's new chain holds a commit whose tree equals the last-held tip's tree, when that tip lies inside the window.

4. **MEDIUM — D5, "The locks are held for seconds".** Steps 1, 2 and 4 are network calls made while the board write lock is held.
   - PATTERN-pair-remote: a failed network call makes every git network call to that host wait, from 2 up to 30 minutes, through `hostwait`.
   - PATTERN-gitrepo-client-boundary: a remote-refs operation passes the pause gate first.
   - Counterexample: origin is unreachable, or a hub pause starts mid-squash. The squash then holds the board write lock for up to 30 minutes, or for the whole pause, and every board write on the machine waits.
   - Fix: do the network steps outside the write lock, or bound the waits under it.

5. **MEDIUM — D5, which "board push lock", and whether the existing push can run under it.**
   - There are two push locks. `Bolt.Sync`/`coalescePush` take `BoardPushLockFile` (`bolt.go:161`). `pushClassified`, `retryBoltPush` and the reconcile mover take `repo.PushLockPath()`, which is `lym-push.lock` (`pushclassified.go:1039`, `originreconcilemoves.go:64`).
   - The locks are gofrs/flock, which is per open file. If the squash holds `BoardPushLockFile` and step 1 pushes through `Bolt.Sync`, it waits on itself until `ErrPushLockBusy`.
   - If it does not hold `lym-push.lock`, a pusher's reconcile in another process can move local `main` between step 2 and step 5. Step 5's ref move then clobbers that move unless it is compare-and-swap.

6. **MEDIUM — D7 and the flow-test criterion, "no old commit is reachable from any ref or reflog".**
   - `Bolt.Pull`'s replay sets unreplayable local commits aside under `set-aside/<slug>/<sha>` tags (`bolt.go:499`, `replay.go:349`), and nothing expires those tags.
   - Counterexample: one set-aside during a realign pins the entire pre-squash board history forever. D6 says only "a conflict restores the starting tip", which misses this path.

7. **LOW — D7, "the next compaction … prunes the objects once they are older than one day".**
   - Objects in a pack take the pack's mtime, and git freshens that mtime: the 220 MiB pack's mtime was 19:03, while the other pack files of the 14:54 compaction keep 14:54.
   - So the first full gc after the squash moves the old objects into a cruft pack. They are pruned only at a later full gc. That can be days later, given the no-live-pair condition already in Open risks.

8. **LOW — D2, "a commit dated before its predecessor counts in its predecessor's day".**
   - Counterexample: one commit dated far in the future by a wrong machine clock. Every later commit then counts in that future day, and nothing folds until that day passes the cutoff, possibly never in practice.
   - A clamp to "now" is needed.

9. **LOW — D4, "only the root's owner machine rewrites".** Per PATTERN-owner-machine, a root with no `prime_owner` recorded reads as owned by no other machine, so every machine runs the job. D2's idempotence and the lease contain the effect, but the stated bound is false as worded.

10. **LOW — Constraints, "the prime dobby's orphan sweep archives and tears down such a pair".** PATTERN-pair-remote counts a pair as an orphan only when no board entry, batten record or open review-pair record names it. A pair whose entry was pruned while its local batten record remains is never swept, so the cleanup claim does not hold for that case.

**Claims attacked**

- D1, only `main`, `origin/main` and `origin/HEAD` reach the old commits — held (measured).
- D2, idempotence on a second run the same day — held. Future-dated skew — broken (8).
- D3, tree checks before the push and a conflict-free rebuild — held.
- D4, switch-off bound — held. Owner-only bound — broken (9).
- D5, lease bound — held. Lock duration — broken (4). Lock identity and self-deadlock — broken (5). Step 5 leaving the working tree and index alone — held while no other process moves the ref (5).
- D6, the rule-coverage claim — broken (1). The last-held tip source — broken (2). The trailer bound — broken (3). Replay conflict restoring the tip — held.
- D7, unreachability — broken (6). Prune timing — broken (7).
- D8, event recorded by the dobby above fabric — held.
- Constraints, the ended-set walk as the only history reader — held for history depth. Orphan cleanup — broken (10).

**Tool calls**

- A grep for the Bolt pull rule's and `JudgeBranch`'s callers, the lock takers and the set-aside tag sites. My context lacked who calls `BoltPullRule`, which lock files each push path takes, and whether Bolt replay writes set-aside tags.
- A read of the `JudgeBranch` body, `Bolt.Sync`'s lock, `acquireWriteLock` and the lock implementation. I needed the records-branch verdict and whether the locks are per-fd flock, to test D5 and D6.
