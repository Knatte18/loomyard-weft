```yaml
lens: interactions
outcome: reported
```

Lens: interactions. Pairs checked:

- D1 board target × D5 board `done` ordering: **broken** (F1)
- D5 records via the pair's pusher × D5 parent-first order × the PATTERN-pair-remote constraint: **broken** (F1, F4)
- D5 "returns done while origin is unreachable" × D6 owner-check wrap × the PATTERN-owner-machine constraint: **broken** (F2)
- D5 owed landing push × D5's own lagging/diverged parent step, for a second local landing on the same parent: **broken** (F3)
- D2 interval kept in the ledger entry × D3 entry dropped when its push lands: **broken** (F5)
- D3 refused target leaves the ledger × D3 all-clear and D4 minutes: **broken** (F6)
- D3 refused target leaves the ledger × D5 past-the-merge read ("while the landing target owes"): **broken** (F7)
- D3 refused target leaves the ledger × D13 landed-pair teardown ("owes no push"): held (the task branch is on origin, so removing the pair loses nothing)
- D5 pull-request owed check × D6 unbounded re-step: held (no cap; the record names it under Open risks)
- D6 waiting runs × D3 summary and all-clear: held
- D2 push-now mark × D5 and D13 "push at once": held
- D2 ceiling × D6 driver wait ceiling (shared key): held
- D2 interval × D4 seconds field: held
- D3 hub file and lock × D4 minutes: held
- D1 prime fast-forward-only × D7 reset rule: held
- D8 hand-off × D2 interval wait: held (the run starts and the pusher waits)
- D8 × D3 ledger write: held
- D13 pair left standing × D3 entry removal on worktree removal: held
- D10 agents' own pushes × D7 reachability: held (an agent pushes from a local branch, so its commits are reachable)
- D11 teardown criterion with pushes off × D13: held
- D12 act.go hold × D1 pair owed rule: held
- D5 merge × D9 merge-in removal: held (different merges)

## Findings

**F1 — BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D5 with D1.
Summary: D5 promises origin never reads the board `done` before the parent push lands. D1 makes the board branch its own pusher target, and the run's records go through the pair's pusher. Neither target waits for the landing target. If `done` is committed locally at Finalize, the board pusher pushes it with the next board commit; so does any other board push, and the board owner write keeps its synchronous push under D1. That can happen before the parent lands.
Evidence: today `MarkTaskDone` calls `board.SetStatusPushed` synchronously, after `pushParent` and `pushRecords` (`internal/loomcli/landingdeps.go:238-244`, `internal/landingshed/finalize.go:956-998`). Every board write spawns `SpawnSync` (`internal/boardengine/spawn.go:24`). The record does not say whether `done` is committed at Finalize or deferred to the landing target, nor what writes it after a crash if it is deferred.

**F2 — BLOCKING, design.** Location: D5, D6 and the D5 acceptance criterion "returns done while origin is unreachable".
Summary: with origin unreachable, D6 turns Finalize's owner-check reconcile into a `git-transport` stop that is re-stepped without end. The Constraints keep the run-scope origin reconcile. `syncParent` reads the parent tips with a fetch. So a local landing waits and never reaches the merge, and the criterion contradicts D6.
Evidence: `internal/landingshed/finalize_owner.go:46-54` (reconcile, `report.Unreachable`); `internal/landingshed/finalize.go:612` (`ReadParentTips(true)`); the record's Constraints line for PATTERN-owner-machine.

**F3 — BLOCKING, design.** Location: D5, first paragraph.
Summary: D5 lets a landing return done with its parent push owed, so the local parent stays ahead of origin. The next local landing on that parent then meets the `ParentAhead` refusal in `syncParent`, a Stuck halt. D5 names only the lagging and the diverged parent, so a second local landing halts during an outage. That contradicts the Goal and D5's "other work never stops".
Evidence: `internal/landingshed/finalize.go:617-620`.

**F4 — MEDIUM, consistency.** Location: Constraints, the PATTERN-pair-remote line, against D5.
Summary: the Constraint says "records side first and code only once it landed, for every target D1 adds". D5's landing target pushes the parent, a code branch, first and the board `done`, a records commit, after. The two state opposite orders for the same target.
Evidence: decision-record Constraints line 198 against D5 line 98.

**F5 — MEDIUM, design.** Location: D2 with D3, and the D2 acceptance criterion.
Summary: D2 keeps each target's last attempt and interval in its ledger entry, and its criterion pins "60 s after a landed push". D3 drops the entry when the push lands. The next commit then finds no last attempt and pushes at once, so a stream of commits pushes once per commit. That undoes D2's "at most once per interval" and its purpose of fewer pushes.
Evidence: decision-record D2 lines 56-59 and D3 line 71.

**F6 — MEDIUM, design.** Location: D3 with D7 and D4.
Summary: a refused target leaves the ledger, so once the rest drain, D3 posts "every branch is pushed" and D4 shows `0m` while the refused branch's commits are still only local. Nothing puts the target back into the ledger, because `Start` refuses while a refused-push record stands, and D3 writes an entry only when the tick starts a pusher. The all-clear's claim is false, and the bar hides unpushed work before a machine switch, which is D4's stated purpose.
Evidence: `internal/runpusher/start.go:126-129`; decision-record D3 lines 70-77, D4 line 91.

**F7 — MEDIUM, design.** Location: D5, the past-the-merge read, with D3.
Summary: the read switches to the local parent only "while the landing target owes a parent push". A refused landing push leaves the ledger, so on a resume the reader goes back to origin's parent, which lacks the merge. The resume then re-drives Finalize and meets `syncParent`'s `ParentAhead` Stuck in place of the refusal's own way forward.
Evidence: `internal/pairteardown/runread.go:271-282`; `internal/landingshed/finalize.go:617-620`; decision-record D3 line 73.

Tool calls:
1. Grepped the `MarkTaskDone` wiring, the `SpawnSync` callers and `RunCommitsAhead`: my context lacked how `done` reaches origin and what the ahead read covers.
2. Read `internal/loomcli/landingdeps.go:230-260`: my context lacked the `MarkTaskDone` closure body, which turned out to be the synchronous `SetStatusPushed`.

I created no throwaway repositories.
