```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Changes and the goal they trace to**

1. **The claim is treated as committed and pushed by the board pusher.** In `internal/boardengine/ownerset.go:430-437` (`pushOwnerCommit`), when the push is still deferred after the retry, a claim now logs, calls `SpawnSync` and returns nil. The other branch returns the old `lym board sync` refusal, now written inline without changing its text. This traces to G1 below.
2. **Doc comments.** The `ErrClaimPushRefused` comment (`ownerset.go:36-38`), the `SetOwners` comment (`ownerset.go:134-137`), the `pushOwnerCommit` comment (`ownerset.go:400-405`) and the package doc's concurrency section (`internal/boardengine/doc.go:447-448`) are edits forced by change 1, because it made the old wording stale.
3. **`TransientBoardClaim` doc comment** in `internal/shedengine/transient.go:29`. Forced by change 1: a held board lock can no longer produce that class.
4. **Test row.** `ownerset_integration_test.go:633, 686-725` renames the row to `ClaimPushStillAheadIsKeptForTheBoardPusher` and asserts the new outcome. Forced by change 1, since the old row pinned the refusal that change removes.

**Decisions and the changes that build them**

The decision record has no plan, so the goal is the board entry under `## Goal`. The record has no `Added after Discussion` entries.

- **G1:** "Treat a claim whose push a held board lock deferred as committed and go on, letting the board's own push carry it." Change 1 builds it, and changes 2–4 follow from it.
- **G2:** "or wait for the lock and retry the push inside the row". The entry offers this as an alternative to G1, joined by "or", so either one meets the goal. The diff takes G1, and not building G2 is no gap.
- **Outcome stated by the entry:** "so a run that starts beside another does not block". Change 1 builds it: `claimBoardEntry` in `internal/battencli/owner.go:229-244` now gets nil and goes on.

**Findings:** none. Every change traces to G1 or is forced by it, and every goal point is either built or is an alternative the entry did not require.

Outside my lens: `internal/stopclass/stopclass.go:13` still says a board-claim stop includes "a start failing on a held board lock", which no longer happens. That stale doc belongs to the affected-set lens.

I made no tool calls and created no throwaway repositories.
