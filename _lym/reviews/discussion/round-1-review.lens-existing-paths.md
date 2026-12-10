```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: tracing the code that already writes or reads each state the record's decisions change.

**Paths traced, per decision**

- D1, board writes through `boardengine.SpawnSync` (`internal/boardengine/spawn.go`): **survives** if the change is made inside `SpawnSync`, since every caller then reaches the pusher.
- D1, `hubreconcile` walk board push and `tendercli` deps pushes, which D1 says keep "their own synchronous push": **breaks**, because both are detached spawns today (F3).
- D1, other `SpawnStatusPush` / `SpawnPairPush` callers (`pairteardown/followup.go:91`, `fabricengine/reconcile.go:193`, `loomcli/pawlwiring.go:103`, `heddlecli/cli.go:173`): **survive** when the change is at the spawn functions.
- D1/D2, `fabricengine.RunCommitsAhead` (`pusherreads.go:111-141`), the read behind the pusher's `Ahead`, `StartIfAhead` and `workRemains`: **survives**, because D1 states the new owed rule and its acceptance criterion pins it.
- D5, Finalize's own `held` read (`parentHoldsWork`, `finalize.go:431-444`), which reads the local parent, on a resume after the merge: **survives**.
- D5, the run reader's past-the-merge read (`runread.go:270-284`, `originParentHolds`): **survives**, since D5 switches it to the local parent.
- D5, the board `done` write (`MarkTaskDone` → `board.SetStatusPushed`, `loomcli/landingdeps.go:235-244`): **breaks** (F1).
- D5, a second run's Finalize on the same parent while a landing push is owed (`syncParent`, `finalize.go:612-622`): **breaks** (F2).
- D5, the protected-branch way forward, adopter-first repair and `archiveHeldParentMerge` in `pushParent` (`finalize.go:960-986`, `816-836`; `finalize_owner.go:179-200`): **breaks**, because nothing handles them once the push leaves Finalize (F4).
- D6, the driver's wait (`drive.go:988-1003`) between steps, with `holdPause` (`drive.go:896-911`) before a step: **survives**; each wait is capped by the ceiling.
- D6, Finalize's owner check on `report.Unreachable` (`finalize_owner.go:53-54`): **survives**. D6 re-wraps only this halt, and `ErrOwnerOriginUnreachable` users (catch-up, adopt, cancel, tender, runread) are untouched.
- D8, the catch-up's ahead read `readRunForCatchUp` (`catchup.go`) through `HasUnpushed`: **survives**.
- D13, the dobby's landed-pair teardown (`dobbydeps.go:511-532`) with D13's guard: **survives**. The orphan and ended-reconcile removals were not traced further.

**Findings**

F1 — **BLOCKING**, design. Location: `_lym/discussion/decision-record.md` D5 (also D1).
- **Summary:** the board `done` is a board-branch commit that Finalize pushes synchronously through `SetStatusPushed`. D5 says the landing target pushes `done` after the parent, but it never says who writes `done`, when, or that `SetStatusPushed` loses its synchronous push, and D1's keep-synchronous list does not name it.
- **What breaks:** either Finalize still blocks on that push with origin unreachable, which contradicts D5's acceptance criterion that it "returns done while origin is unreachable". Or D1's separate board target pushes `done` on its own, ahead of the parent push, which breaks D5's ordering promise.
- **Evidence:** `internal/loomcli/landingdeps.go:235-244` (comment: "The status is pushed before the closure returns, so the landing goes on only once origin holds the done mark"); `internal/landingshed/finalize.go:804-814` and the `markTaskDone` call in `pushParent` (~`finalize.go:993`).

F2 — **BLOCKING**, design. Location: `_lym/discussion/decision-record.md` D5.
- **Summary:** while run A's landing push is owed, run B's local landing on the same parent halts.
- **What breaks:** B's `syncParent` reads `ReadParentTips(true)`, which fetches. On an unreachable origin that returns a plain wrapped error with no transient class of its own. On a reachable origin it reads `ParentAhead`, because A's merge is not yet on origin, and that is a Stuck halt saying "push or reconcile".
- **Why it matters:** D5 settles only a lagging parent (fast-forward) and a diverged one (refusal), plus a pre-lock check for GitHub landings. It contradicts the Goal's "never fails on a transient error" and "Other runs keep committing locally throughout".
- **Evidence:** `internal/landingshed/finalize.go:612-622` (the `ReadParentTips(true)` error path and the `ParentAhead` and `ParentDiverged` Stuck reasons); `internal/loomcli/landingdeps.go:643-651` (`fetch` passed through to `f.ReadParentTips`).

F3 — **MEDIUM**, design. Location: `_lym/discussion/decision-record.md` D1.
- **Summary:** D1's premise is false. It keeps "the board pushes of `internal/hubreconcile/walk.go` and `internal/tendercli/deps.go`" as synchronous pushes "since a caller reads its result". Both are detached spawns whose result no caller reads.
- **What breaks:** kept outside the pusher, they go on recording per-failure pushes, the mail issue #238 is about, so D3's "issue #238's per-push mail ends" does not hold. If they reach `SpawnSync`, which D1 moves, the keep list contradicts D1's own rule.
- **Evidence:** `internal/hubreconcile/walk.go:218` (`spawnBoardSync = boardengine.SpawnSync`), `:231-233` ("The walk never waits on that push"), `:296`; `internal/tendercli/deps.go:141, 148, 151-155` (`SpawnPairPush`, `SpawnStatusPush`, `SpawnSync`).

F4 — **MEDIUM**, design. Location: `_lym/discussion/decision-record.md` D5 (with D7).
- **Summary:** `pushParent` today handles three rejected-parent-push cases: a protected-branch refusal with its own way forward, an adopter-first landing that `archiveHeldParentMerge` archives, and the adopter-first repair note.
- **What breaks:** D5 moves the parent push to the landing target, after Finalize has returned done. The record does not say whether the pusher or D7's refusal record keeps these cases, or who ends such a refusal once no Finalize step remains to halt.
- **Evidence:** `internal/landingshed/finalize.go:960-986` (protected branch, archive, "push it by hand"), `:816-836` (`archiveHeldParentMerge`); `internal/landingshed/finalize_owner.go:179-200` (`adopterFirstRepair`).

**Tool calls**

1. Grepped the `MarkTaskDone` wiring, the push-spawn callers and `RunCommitsAhead`: the manifest lacked who writes the board `done` and the full set of spawn callers.
2. Read `landingdeps.go` `MarkTaskDone`, `tendercli/deps.go`, the `walk.go` push lines, `pawlwiring`, `followup.go` and `reconcile.go` call sites, to check D1's keep-synchronous premise and its other callers.
3. Read `finalize.go:420-450`, the parent-holds wiring, and `drive.go`'s `holdPause` and `wait`: the manifest lacked Finalize's `held` source and the driver's wait and pause code.
4. Read `parentHoldsWork`, `runread.go:150-172` and `adopterFirstRepair`, to check which parent each holds-work read uses.
5. Grepped the `ReadParentTips:` wiring in `landingdeps.go`, to learn whether the parent tip read fetches origin.
6. Read `parentTipsReader` and located `fabricengine` `ReadParentTips` (`parenttips.go:24`), to confirm `fetch=true` reaches the fabric read.

I created no throwaway repositories.
