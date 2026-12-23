```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff to the board entry's goal points and the record's `Added after Discussion` entries.

The board entry has no literal `## Goal` heading. I used its Takes / Delivers / Exports lines, its "Changes to D2" section and its closing rule.

**Per change: what it traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | `finalize_queue.go`: `queueUpkeepOrder` and its step type become two calls, with a comment on the order; order test deleted | Takes (D9), Delivers |
| 2 | `finalize_gate_test.go`, `verifygate_test.go`, `finalize_verify_test.go`, `verifygate_integration_test.go`: gate, verify and fix-review trims, with the beam and unreadable-change rows moved | Takes (D3 gate, verify and fix-review rows) |
| 3 | `fixerrun_test.go`, `fixerattempts_test.go`, `fixer_test.go`: fixer trims | Takes (D3 fixer rows) |
| 4 | `aheadalign_test.go` trims | Takes ("D2 decides them") |
| 5 | `finalize_batch_test.go`, `finalize_queue_test.go`, `finalize_gather_test.go`, `finalize_stand_test.go`: batch, queue and gather trims | Takes (D3 batch, queue and gather rows) |
| 6 | `finalize_preverify_test.go`, `finalize_unlocked_test.go`: what the earlier part left | Takes |
| 7 | `parentguard_test.go`, `guardedrows_test.go`: lock trims and deletion | Takes (parent lock rows); in part against addition 2, see finding 1 |
| 8 | `finalize_recheck_test.go`: new subtest that an error frees the lock | Closing rule: extend an existing flow, no new narrow test |
| 9 | `landing_fixture_test.go`: unused fake fields and helpers dropped | Forced by 2, 3 and 7 |
| 10 | `loom-landing.md`: `guardedrows_test.go` dropped from two rows | Forced by 7 |
| 11 | `loom-landing.md`: `verifygate_integration_test.go` dropped from the resolver row | Forced by 2, which removed the case that used a resolver |
| 12 | `loom-landing.md`: `finalize_gate_test.go` dropped from the `shedfake.MergeShuttle` row | Forced by 2 and 9 |
| 13 | `loom-landing.md`: three test-file entries added to that same row | None, see finding 2 |
| 14 | `no-fake-other-modules.md`, `test-cut-fault-study.md`, `docs/research/README.md`: outcome texts | Forced by the cut (record constraint on research outcomes) |

**Per goal point: what builds it**

| Goal point | Built by |
|---|---|
| Gate, verify, fixer, fix review and realign rows of D3 | 2, 3, 4 |
| Batch, queue, gather, join, pre-verify and parent lock rows | 5, 6, 7. `finalize_join_test.go` is unchanged; D3 keeps it. |
| What the earlier part leaves of the verify, unlocked and pre-verify tests | 2, 6 |
| `aheadalign_test.go` decided by D2 | 4 |
| D9 `queueUpkeepOrder`, with the reason kept in a comment | 1 |
| Emptied stand-in rows updated | 10, 11, 12; 13 goes past it |
| Delivers: only risk rows, and upkeep as two calls | 1 to 7 |
| Exports: no production symbol added | Holds: `finalize_queue.go` is the only production file changed and adds none |
| Addition 1: the fifth risk | 3 and 4 keep record tests, and the commit and description state the risk |
| Addition 2: name the kept test per refusal and verb | Partly built, see finding 1 |
| Closing rule: extend a flow, never a new narrow test | 8, and rows added in 2 and 5 |
| Added entry: approved, waits for the fault study | No code asked for; its two additions are applied |
| Added entry: ten parts, L2 with L3 | Both commits together |

**Findings**

1. **MEDIUM, `scope`**, `internal/landingshed/finalize_recheck_test.go`, where the row belongs.
   - **Summary:** Finalize's refusal to go on after a paused parent lock wait lost its tests, and no kept test of the same refusal through Finalize is named. The board's second addition requires that name before the deletion.
   - **What was deleted:** `TestGuardedRows_PausedLockWaitHalts` drove `Finalize.Call` to a halting Stuck with `ClearPauseAfter` set and no merge. The pause rows of `TestParentGuard_EnsureReasonsAndErrors` went too.
   - **What the texts say:** `a2ad9497b` names `TestFinalize_LockRecheckAndLanding` for both guarded-row tests, but that test has no pause case. `summary.md` lists "the halt of a paused lock wait" under what is removed with nothing in its place.
   - **What remains:** `internal/parentlock/acquire_test.go:291` holds the store's `ErrPaused`. `internal/shedrecipe/entries_verifymerge_integration_test.go`, "halts on a paused parent lock wait", drives the verify-merge gate, not Finalize.
   - **Unguarded code:** the `ErrPaused` cases in `parentguard.go:114-119` and `lockEnding`, as Finalize reaches them at `finalize.go` step 1b2.
   - **Limit on the harm:** `recheckLock` still stops a landing whose lock record does not name the run.
   - **Same gap:** the unreadable lock record at acquire (`parentguard.go:120-121`) also lost its row. The kept unreadable case, `finalize_recheck_test.go:100-112`, covers only the re-check.
   - **Fix:** add a subtest to `TestFinalize_LockRecheckAndLanding` where another run holds the lock and a pause is requested. Assert a halting Stuck, `ClearPauseAfter` and no merge.

2. **LOW, `scope`**, `docs/research/no-fake-other-modules/loom-landing.md`, the `shedfake.MergeShuttle` row.
   - **Summary:** the row gains `finalize_*_test.go`, `autorun_test.go` and `premerge_test.go`, which no goal point asks for and which is untrue.
   - **Evidence:** the board asks only to update a row this part empties, and dropping `finalize_gate_test.go` does that. In `internal/landingshed` the fake now appears only in `finalize_integration_test.go:53-54`. `autorun_test.go:119` and `:193` and `premerge_test.go:75` use `shedfake.RequireOutcome`, not the shuttle.
   - **Fix:** list `finalize_integration_test.go` alone.

No other change lacks a decision, and no other goal point is unbuilt.

**Tool calls**
1. Board entry and decision record: my context held only a summary, and the lens needs the goal text word for word.
2. Commit messages, diff stat, docs diff and `summary.md`: the same reason, for mapping the hunks.
3. Grep for tests of the pause and unreadable-lock refusals, users of `MergeShuttle` and the gate subtests: the manifest lacked tests outside the package.
4. The deleted `guardedrows_test.go`, the old `parentguard_test.go` case names, the old `MergeShuttle` users and `lockEnding`: the base versions and that function were not in context.
5. The verify-merge recipe test and `shedfake` users: to see which verb the only other paused-wait test drives, and whether the added files use the shuttle.

I created no throwaway repository.
