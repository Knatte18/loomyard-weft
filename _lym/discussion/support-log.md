## Interview

The session ran autonomously, so no operator answered; every pick below is an auto-pick recorded in the question ledger.

### Turn 1 — the entry and the board

The entry asks for a daily squash of weft history older than a week, a first-run baseline, a force-push, and a realign of every weft checkout.
It asks to measure first, whether a plain `git gc` or the commit count per operation is the real cost.
No `Decision for weft-history-squash:` note stands, and no other entry touches weft history or housekeeping.

### Turn 2 — exploration

Three exploration subagents and one follow-up answered:

- How Bolt's board branch is written, pushed and pulled.
  A diverged Bolt replays its local commits by entry, a conflict restores the tip, and no path resets a Bolt to origin.
  Task weft branches fork from `main-weft`, and a landing never moves the records side.
- What periodic work exists. Housekeeping's daily compaction runs at a pair's removal:
  a full gc with no other pair live, a geometric repack otherwise.
  The dobby's cache trim runs daily, and there is no hub-wide quiet point;
  hibernate's pause-and-confirm is the nearest one.
- How other machines catch up. They pull and reconcile with fast-forward or replay, and nothing handles a rewritten records branch.
  The one-repository layout keeps the board at origin's `refs/lym/heads/main`.
- Which code reads the board branch's history: only the ended-set walk.
  It looks for a slug absent at origin's tip through older versions of `board.json`, newest first.
  No Bolt commit SHA is stored persistently.
  `fabric` keys are hub-wide, and a key left out of the category map is hub-wide only.

### Turn 3 — measurements

The pack-size figures in the record's Constraints came from piping `git pack-objects --stdout --revs` to `wc -c`, so nothing was written.
They moved the design.
`git count-objects -vH` showed a 316.39 MiB pack and 225.16 MiB loose.
The board branch holds 104.5 of 302.8 MiB, and tags alone hold 181.3 MiB.
The board branch's commits are 36,321 `board sync` and 5,475 `hub events` commits, out of 45,527.
Of the 537 board commits since the 14:54 compaction, 433 rewrote the 1.6 MiB `_lym/events/hub-events.jsonl`.
So the 225 MiB of loose objects grew in four hours from rewrites of the event file, which the daily gc already packs as deltas.
Plain reads stay fast at today's size: `git status` on the Bolt takes 8 ms, `git rev-list --count main` 27 ms,
and a `git log` of the event file's 5,419 commits 0.47 s.
So the commit count costs no operation much; the history's bytes are the cost.
A throwaway repository showed fast-import rebuilding 8,000 commits in 0.58 s, against 5.0 s for 1,000 `git commit-tree` calls.
So the rewrite needs no quiet point.

### Turn 4 — design settled by auto-pick

The picks: board branch only, a tree-preserving fast-import rebuild, a leased push under Bolt's own locks, and a trailer-gated realign verdict.
Then reflog expiry with pruning left to housekeeping, a default-off switch, the prime owner's dobby as trigger, an event record line,
and a board note on the archive tags.

### Turn 5 — lens review

Six lens forks reviewed the first draft; all six returned a report.

- interactions 1, bound-breaker 3, walkthrough 1 (merged): the trailer gate bounds only the first squash. Fixed: D6 now applies only when origin does not descend from the last-held tip, and realigns only from that tip's twin, or by a move when nothing is local and origin folded its day.
- existing-paths 1, bound-breaker 1, interactions 2 (merged): the reconcile and the push retry never reach the Bolt pull rule. Fixed: D6 is one verdict that all three judges consult, with the replay taking an explicit base.
- existing-paths 2, bound-breaker 2, walkthrough 2 (merged): no source named for the last-held tip. Fixed: the newest tracking-ref reflog entry the local head descends from, through the existing tracking-reflog read, kept until the realign succeeds.
- existing-paths 3: the replay computes its own local commits. Fixed: D6 passes the last-held tip as the replay's base and limits the ended set to those commits.
- walkthrough 3, bound-breaker 5 (merged): step 1's push would deadlock on locks the verb holds. Fixed: D5 holds no board lock across steps 1 to 4.
- bound-breaker 4: network calls under the board write lock. Fixed by the same change to D5.
- existing-paths 4: a reconcile between the push and the local move. Fixed: the rewriting machine realigns through D6 like any other, under the movers' locks with a re-judge.
- interactions 3, existing-paths 6 (merged): D5 step 6's push ledger clearing. Fixed by dropping the step, since board pushes are owed by ahead-of-origin and the board key holds landing tips.
- interactions 4, walkthrough 4 (merged): whether a failed attempt uses up the day. Fixed: only a pushed squash or nothing to fold ends the day, and retries come at most hourly.
- walkthrough 5: the cache trim's stamp is per machine. Fixed: D4 keeps a stamp per hub.
- interactions 5: when the event line is written. Fixed: D8 records it after the verb returns.
- bound-breaker 6: a set-aside tag pins the old history. Fixed: stated as a Constraint, since the tag keeps local data the replay could not place.
- bound-breaker 7: pruning takes two full gcs through a cruft pack. Fixed: stated in Constraints and Open risks.
- bound-breaker 8: a future-dated commit holds back every later fold. Fixed: D2 caps the effective day at today, and the D2 test has a row for it.
- bound-breaker 9: with no prime owner recorded, every machine runs. Fixed: D4's bound now says so and names the lease and idempotence that contain it.
- bound-breaker 10: the orphan sweep need not catch such a pair. Fixed: the Constraint now says only that the pair stays standing, as for a run origin never held.
- board-scope 1 (class decision): the entry asks for an operator Discussion before any force-push. Fixed: raised in Open risks as the parent's question, with the scope narrowing.
- board-scope 2: the default-off switch departs from "never by hand". Fixed: named in the same Open risk.
- board-scope 3: rebuild and prune mechanism replaced. Rejected: the fork itself asks no action, and the reasons stand in Rejected alternatives.
- leanness 1: event churn and read timings in Constraints. Fixed: moved to Turn 3.
- leanness 2: D1 repeats Constraints' figures and argues a rejected alternative. Fixed: D1 points at Constraints and drops the pair-pusher sentence.
- leanness 3: the `commit-tree` comparison in D3 and Constraints. Fixed: moved to Turn 3.
- leanness 4: D7's rationale argues against `--prune=now`. Fixed: cut to the housekeeping sentence.
- leanness 5, leanness 6: Notes bullets repeating Constraints and hedging on the push ledger. Fixed: both dropped.
- leanness 7: Auto-mode assumptions restate decisions. Fixed: each line names the pick and points at its decision.
- leanness 8: the ended-set bullet is long. Fixed: the walk's mechanism moved to Turn 2.
- leanness 9: unmarked `fabric.bolt_squash` and `gc.pruneExpire` tokens. Fixed in part: `gc.pruneExpire` is gone and the PATTERN text names the switch in words.
  The key stays spelled in full elsewhere, as PATTERN-config-key-names asks.

## Rejected alternatives

- Squash `main-weft` and the task weft branches too, as the entry's wording allows.
  `main-weft` holds 19.5 MiB, every live pair forks from it, and the archive tags keep its old commits alive.
  Rewriting it would push every live pair's pusher into rescue branches and free nothing while the tags stand.
- Rebuild with `git rebase --onto`, as the entry suggests.
  A rebase checks out a working tree and can stop on a conflict, and replaying a week takes minutes.
  A tree-reusing commit rebuild produces the same trees with no conflict in about a second.
- One `git commit-tree` call per commit: 5 ms each, so about 40 s for a busy week, against 0.58 s for a fast-import stream.
- Stop every writer at a hub-wide quiet point, such as a hub pause confirmed as hibernate does.
  The rebuild takes seconds, and the lease stops every other writer's push from being overwritten.
- Hold the board write lock across the push, as the first draft did.
  The existing Bolt push takes the same locks and would wait on itself, and a host wait would hold every board write for up to 30 minutes.
- Run `git gc --prune=now` after the push.
  git-gc(1) NOTES warn that a prune racing another writer can delete an object that writer is about to reference,
  and housekeeping already compacts daily with a one-day prune expiry.
- A plain `git gc` only, as the entry's measure-first question asks.
  The daily gc already runs and the pack still holds 104.5 MiB of board history, so a gc alone frees none of it.
- Gate the realign on any squash trailer in origin's chain, as the first draft did.
  After the first squash every chain carries one, so it would realign onto a rollback or any foreign rewrite.
- Read a slug missing from every remaining `board.json` version as removed when its run predates the cutoff.
  A run created offline and never pushed would then read as removed and be torn down.
- Keep a backup tag of the old tip for some days.
  It keeps the whole old history alive locally, while the tree checks before the push already prove the rewrite lossless past the cutoff.
- Default the switch on. A force-push of weft is data risk, and a machine on an older lym would see a plain divergence.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (auto-pick): which branches does the squash rewrite? The board branch only (D1), on the pack-size measurements.
  Open for the parent in the record's Open risks.
- Q2 (auto-pick): rebase or tree-reusing rebuild? A fast-import rebuild with tree checks before the push (D3), by the timing in Turn 3.
- Q3 (auto-pick): which quiet point? None; a lease on the read tip, with no board lock across the network (D5).
- Q4 (auto-pick): which machine runs it, and when? The prime dobby where the root is not owned elsewhere, daily, retrying hourly, skipping while the hub is paused (D4).
- Q5 (auto-pick): on by default? No; a hub-wide switch, `fabric.bolt_squash`, that the operator or hub orch turns on from the prime (D4).
- Q6 (auto-pick): how do Bolts follow? One verdict all three judges consult, from the last-held tip's twin or a folded day (D6).
- Q7 (auto-pick): how is space reclaimed? Reflog expiry after the realign, pruning at housekeeping's compaction (D7).
- Q8 (auto-pick): which day boundary, and how long a window? UTC days and a fixed seven days, with no config key (D2).
- Q9 (auto-pick): does the ended-set walk change? No; its conservative answer stands (Constraints).
- Q10 (auto-pick): what of the 181.3 MiB the archive tags hold? A board note (D9), and the scope question to the parent.
- Q11 (open, for the parent): the entry asks for an operator Discussion before any force-push of weft; this one ran autonomously. Raised in Open risks.
