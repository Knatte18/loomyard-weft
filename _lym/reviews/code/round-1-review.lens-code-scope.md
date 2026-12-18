```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** The record holds a Goal only: no `Added after Discussion` entries, no Rulings.
- **G1:** the start's catch-up (`batten run`) pushes the pending board commit itself, the way `lym board sync` does.
- **G2:** the dobby's whole catch-up from origin does the same.
- **G3:** the write that held the lock pushes the pending commit once it releases the lock.
- **G4:** each of these refuses only when that push fails.

**Changes:**
- **C1** — `afterOwnerPush` retries a non-claim write up to `ownerPushAttempts`, a new constant (`ownerplan.go:267-268`, `ownerset.go:30-32`). Traces to G1 and G2. Both catch-up writes reach `pushOwnerCommit`: `battencli/catchup.go:323` through `RegisterMachine`, and `hubgeom/dobbygeom.go:212` through `SetOwners`. It traces to G4 only in part; see finding 1.
- **C2** — `pushOwnerAttempt` runs `syncBoard` on attempts after the second (`ownerset.go:312-324`, call site `ownerset.go:285`). Traces to G1 and G2, "the way `lym board sync` does".
- **C3** — reworded docs and comments: `doc.go:654-656`, `ErrPushDeferred`, `SetOwners`, the `pushOwnerCommit` doc, the `afterOwnerPush` doc. Forced by C1 and C2.
- **C4** — test changes: one `TestBoardWrite_PullAndPushOutcomes/APushThatReturned` row changed and one added, plus the `releaseOnWait`/`wantWaits` rework and the new deferral row in `TestSetOwners`. Forced by C1 and C2.

**Per decision:**
- **G1:** C1 and C2.
- **G2:** C1 and C2.
- **G3:** no change, as the change description claims. A write under the board lock already starts the board pusher once it is done (`board.go:369`, `spawnSync`), so no finding.
- **G4:** C1 in part. A refusal with no failed push remains; see finding 1.

No change in the diff is unrequested scope.

**Findings:**

1. **MEDIUM, scope** — `internal/boardengine/ownerplan.go:267-270` (bound at `internal/boardengine/ownerset.go:32`)
   - **Summary:** The goal says the catch-up and the write "refuse only when that push fails". The diff still refuses with `ErrPushDeferred` once `ownerPushAttempts` runs out, while every push in between returned without error.
   - **Unrecorded:** neither the record nor a ruling holds this departure. The change description lists the bound only as a design decision (`_lym/landing/summary.md`, "The bound is `ownerPushAttempts`, twenty pushes"), not as a parent correction.
   - **Evidence:** `ownerplan.go:270` returns `ErrPushDeferred` once `attempt &gt;= ownerPushAttempts` while the board is still ahead. `pushOwnerAttempt` (`ownerset.go:320-321`) turns a sync whose lock stays held into a nil error, so the refusal follows no failed push. The goal's wording is in `_lym/discussion/decision-record.md:16-17`.
   - **Fix direction:** either refuse only on a real push failure, or have the parent rule that the bounded refusal is accepted.

Tool calls:
1. Grepped `boardengine` for `SpawnSync` and `boardCriticalSection`, and read `SpawnSync` in `spawn.go`: needed to check whether a lock-holding write starts the pusher (G3).
2. Grepped `board.go` 125–200 and the `spawnSync` call sites: the critical section's pusher start was not in the manifest.
3. Grepped `PusherSync` callers and read `board.go` 355–375: confirmed that `spawnSync` runs after every lock-held write (G3).

I created no throwaway repository.
