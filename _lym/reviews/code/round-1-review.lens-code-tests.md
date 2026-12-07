```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, I looked for the test that would fail if it broke, and checked for narrow tests that a broad one could hold.

**Critical behaviour → the test that pins it**

1. **A nudged idle stall still goes on to a piecer and is not lost.** If this broke, the run would stay stuck with no chase. Pinned by `TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall`:
   - rows `NoReplyHandsTheStallOnOnceTheWaitEnds`, `AReplyIsCarriedInTheLineOnceTheWaitEnds` and `AnUnansweredNudgeHandsTheStallOnAtOnce` (`internal/dobbyengine/piecer_test.go:101`);
   - each row asserts that no chase piecer starts before the wait ends and exactly one starts after it.
2. **A row visit gets one nudge, kept in the knock-off memory across ticks.** This guards against a second nudge after a re-exec. Pinned by the same test: every row asserts `len(nudges) == 1`, and the memory is read back from the state record on each probe.
   - Row `AStallThatEndsIsSettledAndItsRowVisitIsNotNudgedAgain` covers a later stall at the same visit.
3. **A stall that ends after the nudge records a lym-settle event.** Pinned by row `AStallThatEndsIsSettledAndItsRowVisitIsNotNudgedAgain`, which compares `wantSettles` with `cmp.Diff`. Only the batched delivery is covered; the wake path through `sendOrch` is untested. That is a single branch, so it is no finding.
4. **The settlement table's `nudge-await` row answers lym at `full` and none at `off` or `halts`.** Pinned by the new row in `TestDecide_ActionRows` (`internal/stopclass/stopclass_test.go:171`).
5. **With no `Nudge` or `NudgeReply` seam wired, chases behave as before.** Pinned by the existing chase tests, which leave both seams nil: `TestKnockOffs_StallChase`, `TestKnockOffs_ChasePrecedence` and `TestPiecer_ChaseOfAnUnsettledHalt`.
6. **The pause keeps the nudge (`holdKnockOffs`): none.** It is not critical: a break costs at most a second nudge, with no data loss and no corrupt record. No finding.
7. **The overrun stall's nudge: none.** It takes the same path through `nudgeTakesStall` as the idle stall, so it is a single case. No finding.
8. **`GoClient.ReplyOutcome` and the outcome mapping in `dobbyNudgeReply` against a real creel daemon: none.** A grep of `internal/**/*_test.go` finds no test calling `ReplyOutcome`. It is not critical by the rubric's definition. A wrong reading either hands the stall on early or waits the bounded ten minutes, and the stall goes on either way. No finding.

**Narrow tests:** none. The new test is one table-driven test of a new behaviour family, and the existing tables don't fit it:
- `TestKnockOffs_StallChase` asserts orch and Slack lines.
- `TestKnockOffs_ChasePrecedence` asserts chase keys.
- `TestPiecer_RunNotice` covers run notices, not chases.

Its expected values are literals, so it is not tautological.

**Findings:** none from this lens.

I created no throwaway repositories.

Tool calls:
1. Grepped `internal` test files for `ReplyOutcome` and `WaitInject(` callers, and listed the top-level tests in `piecer_test.go` and `knockoff_test.go`. My context held neither the existing test inventory nor the boundary-test coverage.
2. Read the heads of `TestKnockOffs_StallChase` and `TestPiecer_RunNotice` and the idle mentions in `knockoff_test.go`, to judge whether the new test duplicates or belongs as rows in an existing broad test. My context did not hold those test bodies.
