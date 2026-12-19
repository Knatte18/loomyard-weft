```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside its own lines: callers, docs, research preambles, commit trailers and rule documents.

**Per change, the set found and whether it is covered**

1. **`TestReconcileOrigin_EndedRuns`: shared hub, dropped rows, `snapshot` moved to `removed`, failed-push case merged.**
   - Callers: the helpers `newReconcileHub`, `publishBoard`, `reconcileHub` and `teardownRecorder` are unchanged and still used. Covered.
   - The `reconcile` helper of `TestReconcileOrigin_OwnedElsewhere` is still used by its other subtests. Covered.
   - File header lines 4–6 were updated. Covered.
   - `docs/research/test-git-call-sources.md` names these tests only in its measured figures. That is a measurement report and is exempt. Covered.
   - The study's preamble and index entry say nothing of this change, which acts on its pair-cost recommendation. Not covered: finding 1.
   - Commit trailers: the `repo_advanced` trailer has no measured cause. Finding 2. The rows trailer rests on named `fabriccore` tests, so it falls under the "another test holds it" exemption. Covered.
2. **`TestBoltReplayByEntry` one-repository case: plain clone in place of `hubforge.CloneSecond`.** The file header was updated at line 9. No other reference to the second hub remains in the file. Covered.
3. **Sync: `TestSync_CommitsEveryFileTheRenderOfABoardWriteMade` folded into a renamed step.**
   - Nothing outside the diff names the old test or the old step name. Covered.
   - `newBoardRepo` and `newBareRemote` are still used by `sync_integration_test.go:96-97` and `ownerset_integration_test.go:55-58`, so no test-only helper is orphaned. Covered.
4. **`TestBoard_SetStatusPushed` collapsed to the unreachable case.**
   - `docs/research/speed/test-time-measure-2026-11-27/report.md:111` names the old subtest `UnreachablePushKeepsTheCommitLocal`, which no longer exists. That file is a dated measurement report, so it is exempt. Covered.
   - The done-mark test's doc comment was updated. Covered.
   - The success row's empty-backoff assertion is dropped with no trailer. Not covered: finding 3.
5. **PATTERN entries.**
   - No declared PATTERN changes, and the diff does not edit `PATTERN.md`. Covered.
   - `PATTERN-research-preamble` applies through change 1. Finding 1.
   - `PATTERN-test-speed`, `PATTERN-test-isolation` and `PATTERN-test-only-code`: no other violation found.

**Findings**

1. **BLOCKING — consistency — `docs/research/test-git-call-sources.md:3-25` and `docs/research/README.md:598`**
   - **Summary:** The change acts on the study's recommendation to cut per-test pair builds and second clones in `internal/boardengine`, but it does not update the report's `outcome` preamble or its index entry. `PATTERN-research-preamble` requires both.
   - **Evidence:**
     - `pattern/PATTERN-research-preamble.md`: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
     - The task's board entry cites this study as its reason.
     - The summary's first line restates the study's finding, at `_lym/landing/summary.md:4`.
     - The preamble still says "with second clones still built per test" (`test-git-call-sources.md:15`), and the diff removes one such clone (`boltreplay_integration_test.go:533-541`).
     - Other tasks that acted on this study recorded their before and after figures in it, at lines 16–25.
   - **Fix:** Add an outcome clause for this task, with the package's measured figures, to both the preamble and the index entry.

2. **MEDIUM — consistency — commit `ffe69b6d1`, trailer `Loosened-Check: TestReconcileOrigin_EndedRuns — the repo_advanced mutation …`**
   - **Summary:** The trailer's cause is a structural consequence of sharing the hub, not a measurement. It also overstates what still covers the check: no surviving test asserts a `KindRepoAdvanced` mutation of the Bolt from `ReconcileOrigin`.
   - **Evidence:**
     - The Bolt replay case at `originreconcile_integration_test.go:469-483` checks `HEAD == originHead` and counts `KindTagCreated` only.
     - The only remaining `KindRepoAdvanced` asserts in the package are in a Bolt `Pull` at `boltreplay_integration_test.go:335`.
     - `fabricengine`'s asserts at `broadreconcile_test.go:259` cover pair repositories, not the Bolt.
   - **Fix:** Assert the Bolt's `repo_advanced` mutation in the Bolt replay case's moving reconcile, or give a measured cause.

3. **LOW — consistency — `internal/boardengine/statuspushed_integration_test.go:367-449` (diff)**
   - **Summary:** The dropped `PushesBeforeItReturns` row also asserted that a push which reaches origin waits out no backoff (`wantBackoff` nil). No `Loosened-Check` trailer names this, and the summary says the done-mark rows "cover everything the dropped row asserted".
   - **Evidence:** `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` passes a nil sleeper to `openStatusBoard` and asserts no delays (`statuspushed_integration_test.go:148-171`). The summary's claim is at `_lym/landing/summary.md:23-24`.
   - **Fix:** Record delays in the done-mark rows and assert none, or name the drop in a trailer and in the summary.

I created no throwaway repositories.

**Tool calls**
- grep across the repository for references to the removed and renamed tests and helpers. My context lacked their callers outside the diff.
- grep of the matching report line, the cost rules in `PATTERN-test-speed` and the hub template registrations. I needed to place the reference I had found.
- read of the study's preamble and the `PATTERN-research-preamble` background. My context lacked the background file.
- grep of the study's index entry and of stale second-hub wording in the changed files. I needed to confirm the index entry was missing the update.
