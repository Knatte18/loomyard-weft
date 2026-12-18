```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads, calls or describes it, and flag what the diff leaves wrong.

**Per change, the affected set found:**

- **`afterOwnerPush` now retries a non-claim write up to `ownerPushAttempts`.**
  - Its test row in `ownerplan_test.go:499-500` is covered. The refusal is still asserted at the last attempt.
  - Consumers of `ErrPushDeferred` all still match on the error type, which the diff keeps:
    - `loomcli/aheadwiring.go:164` (`writeThroughDeferredPush`)
    - `battencli/drive.go:154`
    - `dobbyengine/starts.go:762,786`
    - `shedtransient.go:54`
  - Prose about that error:
    - `ErrPushDeferred` doc (`ownerset.go:43`): covered.
    - `boardengine/doc.go:652-656`: covered.
    - `registrysetter.go:165`: still accurate.
    - `shedtransient/doc.go:15` and `shedengine/transient.go:32` say "past its retries": still accurate.
    - `dobbyengine/doc.go:148,815`: still accurate.
    - `dobbyengine/geometry.go:23-24`: not covered (F1).
- **`pushOwnerAttempt` routes attempts after the second through `syncBoard`, using `ownerPushRetryWait` as the lock wait.**
  - The `ownerPushRetryWait` doc at `ownerset.go:27` is not covered (F2).
  - The `pushOwnerCommit` doc is covered.
  - The `SetOwners` doc is covered.
- **`pushOwnerCommit`'s callers:**
  - `SetOwners`: covered by the integration rows.
  - `writePushed` (`board.go:504`), which serves both `SetStatusPushed` and `SetAheadOf`.
  - `commitBoardWriteAndPush` (`registrysetter.go:187`), which serves `RegisterMachine`.
  - None of their signatures change. Their docs still read true.
  - The change description's list of affected writes leaves out the ahead_of write (F3).
- **Integration test `deferrals` table:** the switch from `releaseOnSleep` to `releaseOnWait`/`wantWaits` is covered. The old exact one-wait assertion now holds per row, so nothing is loosened.
- **PATTERN rules:**
  - The directive declares no PATTERN changes, so nothing has to land.
  - `PATTERN-daemon-wakeups`: not engaged, because the new wait is bounded.
  - `PATTERN-pair-remote.md:109`: unaffected. A deferral is not a refused push, and both push paths write the same deferred record (`pushreplay_integration_test.go:188-205`).
- **Research doc `docs/research/loom/lym-state-map-2026-11-15.md:233,254`:** it says "one retry after 1 s". It is a dated snapshot, so it is not flagged.
- **Commit trailers:**
  - The first commit's `Loosened-Check: TestOwnerPlan/APushThatReturned` names a test that does not exist.
  - The second commit names `TestBoardWrite_PullAndPushOutcomes/APushThatReturned`, which exists (`ownerplan_test.go:486`). The range therefore carries a correct trailer, so this is no finding.
  - The `Root-Cause` trailer names the defect in `afterOwnerPush`, which the diff touches.

**Findings:**

- **F1. LOW, consistency.** `internal/dobbyengine/geometry.go:23-24`
  - The `PassExitBoardPushDeferred` doc still says a held board lock deferred the write's push "past its retry", meaning the single retry.
  - That exit now comes only after `ownerPushAttempts` attempts, the later ones board syncs.
  - Evidence: `geometry.go:24`, `ownerplan.go:267-270`.
- **F2. LOW, consistency.** `internal/boardengine/ownerset.go:27`
  - The `ownerPushRetryWait` doc says it is how long the write waits before pushing again "after a held lock deferred the first push".
  - It is now the wait before every later attempt, and also the lock wait `pushOwnerAttempt` passes to `syncBoard`.
  - Evidence: `ownerset.go:308`, `ownerset.go:319`.
- **F3. LOW, consistency.** `_lym/landing/summary.md`, first paragraph
  - It says the writes that gain the fix "are the owner write, a run's status write and the machine registration a catch-up makes".
  - `SetAheadOf` goes through the same `writePushed` → `pushOwnerCommit` path, so the ahead_of write gains it too.
  - That write is also wrapped by `writeThroughDeferredPush`'s own retries, so the description understates what changed.
  - Evidence: `board.go:449-453`, `board.go:504`, `loomcli/aheadwiring.go:153`.

I created no throwaway repository.

Tool calls:
1. grep of docs, `pattern/`, `PATTERN.md` and stencils for old single-retry wording, and of boardengine tests that hold the board lock, plus reads of `dobbyengine/doc.go` and `shedtransient/doc.go`. None of these were in the manifest.
2. grep of `pushreplay_integration_test.go` and other tests for `ErrPushDeferred` and held-lock writes, to find tests that assert the changed behaviour. Not in the manifest.
3. read of `pushreplay_integration_test.go:170-215`, to see whether a held-lock deferral writes a failed-push record. Not in the manifest.
