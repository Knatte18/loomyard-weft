```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: for each guard, refusal or branch a card adds, whether a real entry point can reach it and whether the site it guards recurs on an unguarded path.

**Guards, reachable or not**
- Card 9 `RecordsHold` in `PushRun`: reachable from the pair pusher, the catch-up, PR-Review's `PushTask` and `pullRequestRecordCommitter`, codetipsettle's `PushTip`/`GiveUp`, beam `PushBeam` and the hand-over's owed push. **The guarded site recurs unguarded at `lym fabric push`** (finding 1).
- Card 9 `CodeCeiling` in `PushRun`: reachable, and **it also fires on the parent pusher's own beam push**, which it must not (finding 2).
- Card 19 `ErrLandingStands` in `Teardown.Run`, `RemovePair` and `EndForCancel`: reachable from `lym fabric remove` (remove.go:88, :97 → `td.Run`), the reconcile's ended teardown (originseams.go:181 → `t.Run`), `RemoveHandedOverPair`, `RemoveOrphanPair` and `HandOver` → `RemovePair`. **Batten cancel mutates before the check** (finding 3).
- Card 19 `tearDownLeftover` landing check: reachable. `leftoverKind` gives `LeftoverLanded` for `runfsm.Landed` (dobbyengine/leftover.go:83), and card 15's local past-the-merge read can produce that while the entry stands.
- Card 19 `HandOver`'s skip of the removal while a landing stands: reachable from a rejected pair push in `PushRun` that meets a takeover entry (handover.go:104-106).
- Cards 5 and 6, the pass's and the starter's level removal "unless it holds landings or `HeldRecords`": **unreachable for a held pair**. The pair never reads level (finding 4).
- Card 11, step 4's refusal of a landing commit no entry records: reachable after a kill between the merge and `LandLocally`. **It also fires on the commit of a landing step 2 dropped**, a state the card did not aim it at (finding 5).
- Card 11, step 4's owned-elsewhere refusals and the `PushTip == nil` guard: reachable, and harmless (`settleParent` runs only on entries holding landings).
- Card 13 `parentPushBlocks`: reachable before the lock (PR record or mode on disk) and under the lock after `landing.merge`.
- Card 3 `failedHalt` suppression under a held driver lock: reachable, since the step runs while the Go driver holds `DriverLock`. `RunView.Waiting` in the gap before the record is reachable.
- Card 6 `TargetRefused`:
  - board: reachable, because `pushClassified` writes Bolt-side records (failedpush.go:253, pushclassified.go:133);
  - landing: reachable through card 10's `not_fast_forward` and `held_back` records.
- Card 16 `primeAheadByOwedTips` and Land's `git-transport` mark: reachable.
- Card 17's `Held` branch: reachable.
- Card 18 `unmadeOriginCommit`: reachable inside `resetUnnamedTip`; D7 settles the other origin moves.
- Card 12's `PushSkipped` branch and its `git-transport` owner and fetch reads: reachable.

**Findings**

1. BLOCKING, design, card 9 (`internal/pairteardown#PushRun`, `internal/fabriccli/weft_verbs.go`).
   - **Summary:** the records hold is put only in `PushRun`, but `lym fabric push` in a task pair's worktree calls `fabricengine.PushPairAnchored` directly with no `RecordsHold`. While the run's landing entry stands, or past a drop as `HeldRecords`, it sends the held records commit and every commit after it. D1 says no synchronous push of a run's pair records does that, and D5 binds the hold to every push of the run's pair records.
   - D7 names that same verb as the way forward for a hand-commit refusal in the task worktree, so a run can reach it with a landing standing.
   - Card 9's Bound covers only a beam's worktree. Even there, a beam that itself landed on the prime has its own records commit held, and `lym fabric push` sends it whole.
   - **Evidence:** weft_verbs.go:314 (`PushPairAnchored(l, opts, fabriclayout.PairPush{LockWait: ..., Here: here})`); card 9 lines 29-35.

2. BLOCKING, design, cards 9 and 11 (`internal/pairteardown#PushRun`, `plan:internal/runpusher#settleParent`).
   - **Summary:** card 11 step 5 pushes a beam parent through "the beam pair's `PushRun` with that tip as its code ceiling". But `RunPush` gains no ceiling field (card 9 lists no `RunPush` edit; card 5 adds only `SingleAttempt`), and `PushRun` derives `CodeCeiling` itself as the first parent of the oldest landing's tip whenever the beam's target holds landings.
   - So the parent pusher's own push stops below every landing commit. Origin's beam branch never holds a landing tip, step 1's settle never fires, and every landing on a beam parent stays owed for good. Its run's pair hold and the D13 teardown refusal then last for good too.
   - **Evidence:** handover.go:22-37 (`RunPush` fields) and :94-101 (the `PairPush` build); card 9 lines 32-33; card 11 line 62.

3. BLOCKING, design, card 19 (`internal/pairteardown#Teardown.EndForCancel`, `internal/battencli/cancel.go`).
   - **Summary:** D13 requires every teardown to refuse before any mutation while the run's landing entry stands. Card 19 puts the check for `lym batten cancel` in `EndForCancel`, "before it ends any process".
   - Batten cancel reaches `EndForCancel` only after `ExemptGate` (cancel.go:317), `TakeMarker` (:370), and `WriteIntent` plus `CommitRecord`, whose push is spawned (:383-390). A cancel intent therefore reaches origin for a run whose work stands merged on the local parent.
   - The earlier "reached its parent" refusal (cancel.go:341) does not cover this. `childParentHolds` reads `OriginParentHoldsTaskWork` while pushes are on (cancelcmd.go:479-482), which is false exactly while the landing push is owed.
   - Fix direction: have the cancel's probe phase read the landing entry before `TakeMarker`/`WriteIntent`, or move the check there.
   - **Evidence:** cancel.go:310-393; cancelcmd.go:473-483; card 19 lines 68-70.

4. MEDIUM, design, cards 5, 6, 8 and 9 (`internal/runpusher#pushUntilLevel`, `internal/fabricengine#RunCommitsAhead`).
   - **Summary:** card 9 pushes a held pair's records only to `&lt;hold&gt;^`, so the records branch stays ahead by the held commit. `RunCommitsAhead` (card 8 widens it; records-side read unchanged) keeps reading the pair ahead.
   - Card 5's "level, the pass removes the entry unless it holds landings or `HeldRecords`" branch is therefore never reached for a held pair. The pusher re-pushes every interval for as long as the landing stands, and after a drop until `lym fabric remove`. Each "landed" stop-short push resets the interval to the base. The dobby's starter keeps restarting it, and D3's period, summary and all-clear stay open.
   - No card defines `Ahead` as excluding held commits.
   - **Evidence:** run.go `pushUntilLevel` loop (`ahead, err := deps.Ahead(); if !ahead { return false, nil }`); card 5 line 53; card 9 lines 25-26.

5. MEDIUM, consistency, card 11 (`plan:internal/runpusher#settleParent`).
   - **Summary:** step 2 drops a landing whose work origin holds under another commit by removing its entry. When other local commits stand on the landing commit, it refuses naming a rebase.
   - On the next pass, step 4's "a landing commit `LandingCommits` names for a run no landing records" check also matches that dropped commit, since the trailer stays and the entry is gone. It refuses the same tip with the way forward `lym loom resume` in the run's task worktree.
   - That resume cannot record a landing: card 12 records only while origin's parent lacks the work, and here origin holds it. For a run owned elsewhere the task worktree has been handed over and removed. Two refusals of one tip then name conflicting ways forward, and one of them is dead.
   - **Evidence:** card 11 lines 52-55 and 60; card 12 line 73.

Throwaway repositories created: none.

Tool calls:
1. Read `childParentHolds`, `LeftoverLanded`'s uses, boardengine's failed-push writers and `RefusedPushStands`: to check cancel's reached-parent read, the dobby's landed classification and the board refusal record. The manifest lacked these.
2. Grepped every writer of failed-push records, the Bolt-side records, and `leftoverKind` in dobbyengine/leftover.go:70-95: to confirm the board's refusal guard is reachable and how a landed leftover is classified.
3. Read `teardownEnded` in originseams.go:155-200 and `settleBoardClaim`'s push lines: to confirm the reconcile's ended-entry teardown goes through `Teardown.Run`, one hop beyond the manifest.
