```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I checked which existing code paths read, write or move the state that D2 to D8 introduce or change.

**Findings**

1. **BLOCKING, D6.** The realign verdict sits in `fabriccore/boltpull.go`, but two of the three paths that meet a rewritten board branch never consult that rule.
   - The origin reconcile judges the Bolt through `fabriccore/originjudge.go`. For a records repository where neither tip contains the other, it returns `BranchNeedsReplay`.
   - `originreconcilemoves.go:284` then calls `replayBolt(rec, l, worktree, originHead, ended)` and moves the Bolt itself, without going through `BoltPullRule`.
   - The Bolt push retry runs `pushclassified.go:1070` `replayBoltOntoUpstream`. It computes `ahead := repo.CommitsNotIn(head, upstream)` and calls `replayBolt` directly.
   - So the record's claim that the pull, the push retry and the reconcile reach the same rule is false for two of them.
   - After a rewrite, those two paths treat the whole old history (about 45k commits) as local commits. The ended-set read then covers every slug in history, and they replay or conflict.
   - These paths run first on other machines: the dobby's catch-up reconcile, every pair pusher's pre-push reconcile, and the board pusher's rejected-push retry. The pull's verdict would never get a chance.
   - D6 has to put the verdict where all three paths read it: `JudgeBranch` for the Bolt, plus the shared replay entry.

2. **MEDIUM, D6.** The record never says where "the origin tip this Bolt last held before the rewrite" comes from. The existing reads lose it.
   - `BoltPullRule` asks for the fetch in `PhaseOrigin` before it reads the upstream under the lock. The fetch refspec is forced (`+`), so `readUpstream` and `UpstreamSHA` already see the new tip.
   - The same holds for the reconcile's fetch and for `Bolt.Pull`, which fetches through `fetchForPull`.
   - The old tip survives only in the tracking ref's reflog.
   - The code already has a mechanism for this: `originreconcile.go:236` `trackingReflog` plus `classifyRewrite`, which produce `RewriteRewound` and `RewriteRewritten`. Today it is limited to `facts.Repo == RepoCode`.
   - D6 should name this reflog read, or extend `classifyRewrite` to the Bolt, rather than imply a fresh fact.

3. **MEDIUM, D6.** `replayBolt` and `runReplay` take only `upstream` and compute the local commits themselves; `replayBoltOntoUpstream` reads them as `CommitsNotIn(head, upstream)`.
   - D6 says to replay "the local commits after that old tip". That needs an explicit base passed into the replay, which the record does not mention.
   - The replay also drops seed commits of ended runs, using an ended set computed over those local commits. With an unbounded local set, that ended-set read walks the whole history.

4. **MEDIUM, D5 (rewriting machine).** There is a window between the leased push (step 4) and the local move (step 5).
   - In that window, this machine's own origin reconcile can fetch and see origin as a non-descendant of the local Bolt. Pair pushers run it before each push, and so does the dobby.
   - It would take the replay path from finding 1.
   - The record does not say whether `replayBolt` and the reconcile mover take the board write lock and re-read after waiting, which is what would keep the squash's result intact.
   - The fix is to state that every Bolt mover takes the board write lock and re-judges under it, or to have the verb hold the remote-refs lock across steps 2 to 5.

5. **LOW, D7 against D6 on an absent machine.** D6 depends on the tracking ref's reflog entry of the old tip.
   - Housekeeping's `git gc` on that machine expires unreachable reflog entries after `gc.reflogExpireUnreachable`, which defaults to 30 days.
   - The entry is written at fetch time, so it is normally recent and the risk is small.
   - The record could state that D6 reads the reflog before any expiry and that D7 runs only after the realign.

6. **LOW, D5 step 6.** The push ledger's `BoardKey` entries hold landing tips (`Landing.Tip`, read through `OwedTips`), not pushed Bolt heads.
   - The record presents "no tip from the old history" as a requirement, but it may not apply at all.
   - Board pushes are owed when the board is ahead of origin, not by ledger tips.
   - The step should be reworded as "verify the board key holds no landing tip", or dropped.

**Paths traced, per decision**

- **D2, D3:**
  - `fabriccore.EndedSetNext` / `readEndedSet` from `landing.go`: reads at HEAD for one recent slug. Survives.
  - The ended-set reads in `pull.go`, `bolt.go`, `pushclassified.go` and `originreconcilemoves.go`: for pruned old runs they keep the stated conservative answer. Survives as the record's constraint says.
  - `originreconcile.go:461` reads the ledger at the tip only. Survives.
- **D3:**
  - The `readGoGit` cache in long-lived processes rebuilds its index when fast-import adds a pack. Survives.
  - Housekeeping gc running at the same time only prunes objects older than one day, and fast-import's objects are fresh. Survives.
- **D4:** the hub-pause skip agrees with PATTERN-pair-remote, under which a hub pause holds the board's push. Survives.
- **D5:**
  - Local board writes and board pushes take the board write lock and the board push lock. Survives.
  - The same-machine reconcile window. Unclear (finding 4).
  - The single-repo forced fetch refspec plus a leased push through the namespace. Survives.
- **D6:**
  - The Bolt pull. Survives, but the old-tip source is unstated (finding 2).
  - The origin reconcile, through `JudgeBranch` → `NeedsReplay` → `replayBolt`. Breaks (finding 1).
  - The Bolt push retry, through `replayBoltOntoUpstream`. Breaks (finding 1).
  - The board pusher `SyncBoardIfOwed` / `Bolt.Sync`: through the retry. Breaks (finding 1).
  - The synchronous owner write push: through `pushClassified`'s retry. Breaks (finding 1).
- **D7:**
  - Housekeeping's full gc only when no other pair is live, a geometric repack otherwise. Survives; already stated as a risk.
  - Reflog expiry against tracking-reflog readers. LOW (finding 5).
- **D8:** the event record write goes through `hubevents` under the board write lock after the verb returns. Survives.

**Tool calls**

1. Read `fabriccore/boltpull.go`'s facts and rule, and grepped the `bolt.go` side reads, to see how the pull computes the local commits and when it fetches. My context had only the existence of the action names.
2. Grepped `originreconcile.go`, `originreconcilemoves.go`, `originjudge.go` and the push retry, to see whether the reconcile and the push retry reach `BoltPullRule`. My context had only a subagent's summary.
3. Read `classifyRewrite` and `trackingReflog` around `originreconcile.go:230` and `JudgeBranch`'s state switch, to see the existing rewrite detection and how the Bolt is judged. My context lacked both.
4. Grepped `replayBolt` / `runReplay` and the push ledger's `BoardKey` / `OwedTips`, to check what the replay takes as input and what the board key holds. My context lacked both.
