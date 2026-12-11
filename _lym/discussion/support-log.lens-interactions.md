```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked the pairs of decisions in the record that act on the same state, and the acceptance criteria against the decisions they touch.

**Findings**

1. BLOCKING — D6 with D2: the trailer condition in D6 stops being a bound after the first squash.
   - D2's baseline commit carries `Lym-Bolt-Squash: baseline`, and it stays in origin's chain from then on.
   - D6 realigns whenever origin's chain holds a trailered commit and local descends from the last origin tip this Bolt held.
   - After the first squash, any non-descendant origin passes that condition. This includes a manual or foreign force-push.
   - It also includes an ordinary diverged pull: local is the old tip plus local commits, origin is the old tip plus other machines' commits. That pull is now routed to the realign verdict instead of today's merge-base replay.
   - So D6's bound ("A rewrite of origin without the trailer … is never realigned") is false from day two.
   - Fix: gate D6 on origin's chain no longer containing the last-held tip, and on a trailered commit that origin gained after that tip, for example a squash commit newer than the last fetch. Keep today's path first whenever origin descends from the last-held tip.

2. MEDIUM — D6's claim that the pull, the Bolt push retry and the origin reconcile "reach the same rule".
   - The exploration showed that `ReconcileOrigin` judges through `fabriccore.JudgeBranch` (`BranchNeedsReplay` and `RewriteRewound`), not through `boltpull.go`.
   - D6 names only `boltpull.go`. The reconcile, which other machines run at catch-up and before every pair push, would meet the rewrite through a different verdict than D6 defines.
   - Fix: D6 should name both rules, or state that the reconcile's Bolt branch delegates to the Bolt pull verdict.

3. MEDIUM — D5 step 6 with D6: the push ledger is cleared on one machine only.
   - D5 clears old-history tips from the board key of the push ledger on the rewriting machine.
   - D6 says nothing about the ledger on a realigning machine, and that machine-local ledger may hold board tips from the old history.
   - Fix: D6's realign should leave that machine's ledger board key the same way D5 does.

4. MEDIUM — D4 against D5: whether a failed attempt uses up the day is unclear.
   - D5 says a lease refusal is retried at "the next attempt", and that step 2 stops when local and origin differ. D4 and the dobby acceptance criterion allow "at most once per UTC day".
   - The record does not say whether a refused or stopped attempt counts as the day's run.
   - If it counts, the retry waits a day. If it does not, nothing bounds the retries in a day.
   - On a busy multi-machine hub, step 2 can fail often, because it never pulls a Bolt that is behind origin.
   - Fix: count only an attempt that pushed, or that found nothing to fold, as the day's run, and bound the retries per day. Alternatively, have step 2 pull before comparing.

5. LOW — D8 with D5: when the event line is committed.
   - The event line is itself a Bolt commit made through `hubevents` under the board write lock, and D5 holds that lock for the verb's whole run.
   - The record implies the line is written after the verb returns but never says so.
   - Writing it inside the verb would deadlock, or would make a commit between the fetch and the lease. The record should state the order.

**Pairs checked**

- D2 with D3, group tree and dates against the tree check: held.
- D2's prefix and monotonic-day rule with D3's "commits after the cutoff" check: held.
- D2's trailer with D6's gate: broken (finding 1).
- D3's timing with D5's lock hold: held.
- D4's pause skip with D5 step 1 pushing owed board commits: held.
- D4's once-a-day rule with D5's lease and step-2 retries: unclear (finding 4).
- D5 step 5 moving refs with D7's reflog expiry: held.
- D5 step 6 with D6, ledger: broken on realigning machines (finding 3).
- D6 with the origin reconcile and `JudgeBranch`: unverified (finding 2).
- D6 with D7, expiry after realign and conflict-restore: held.
- D7 with housekeeping prune and the Open risk: held.
- D8 with D5's board write lock: order unstated (finding 5).
- D1 with D6, only the Bolt pull rule touched: held.
- D1 with D9: held.
- D4's switch with D6 always active: held; realign is needed whatever the local switch says.
- Constraint "ended-set walk unchanged" with D2 folding: held, as the record states.

**Acceptance criteria**

- The tier0 test for D6 should add a row for an ordinary divergence after a prior squash. That row would catch finding 1.
- The flow test's "no old commit reachable" holds given D6's expiry step.
- The dobby test's "at most once per UTC day" inherits finding 4.

I made no further tool calls.
