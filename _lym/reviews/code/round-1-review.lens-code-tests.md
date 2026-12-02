```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, I named the test row that would fail if it broke.

**Behaviour → pinning test**
1. A severe chase covers a later stall at its stop, and the cover lasts across a dobby restart. `Place` must persist for the restart to work. Pinned by `TestSevereHalts_ChasePrecedence/AnArbiterChaseCoversTheOrchHaltAtItsStopAcrossARestart`: a broken cover, or a `place` that does not persist, lets the halt be chased later in that row.
2. A slow chase covers no later severe stall at its row, and that stall is still posted under `full`. Pinned by `AnIdleChaseCoversNoLaterQuestion` and `AnIdleChaseCoversNoLaterVerifyStall`.
3. A slow chase covers a later slow stall (idle over overrun, or the reverse). No row pins this. It is a single case, and a break only adds a chase, so it is not critical and gets no finding.
4. A severe chase covers a question at its row, and the question is chased once the cover ends, with `LiftedAt` reset. Pinned by `AQuestionCoveredByAVerifyChaseIsChasedOnceTheVerifyEnds`. Its middle `requireChases(t, s, 1)` catches a missing reset, because the question would otherwise be chased on the tick the cover ends.
5. A chased stall held by a pause covers nothing after the lift, and the covered stall counts from the lift. Pinned by `AQuestionCoveredByAVerifyChaseIsChasedFromTheLiftOfAPauseThatHeldBoth`.
6. A chased stall leaves memory when it ends.
   - At a row: pinned by `AnAnsweredQuestionCoversNoLaterIdleStall`, since the question and the idle stall share the place `row-Plan-Write-*`.
   - At a stop: pinned by `AnUnsettledHaltCoveredByAnArbiterStallIsChasedOnAwakeTimeOnceItEnds`.
7. Cover-end interval on awake time across a machine sleep. Pinned by `AnUnsettledHaltCoveredByAnArbiterStallIsChasedOnAwakeTimeOnceItEnds`.
8. `readStopStall` returns the arbiter and unsettled-halt stalls together, arbiter first. Pinned by the same row and by `TestSevereHalts_UnsettledHalt`.
9. Arbiter and unsettled-halt chase lines name "since" and the way forward, at a child stop and at a batten stop. Pinned by the updated rows of `TestSevereHalts_ArbiterStall`, `TestSevereHalts_UnsettledHalt` and `TestSevereHalts_ARecordedArbiterStallKeepsItsMemoryThroughAFailedRead`. The "since" values come from an independent clock literal.
10. A record with no `place` covers nothing and is covered by nothing. No row pins this; it is not critical, so no finding.
11. Under `full`, a D4 stall is posted after its chase, and a pause holds a chase. Pinned by the existing `UnderFullTheArbiterStallIsPostedOneIntervalAfterItsChase` and the existing pause rows.
12. The deleted row `AnOrphanedAttemptBesideAHaltStampedOrchIsChasedAsTheArbiterStall` is folded into item 1's row, which asserts the same arbiter chase key and adds the restart. The arbiter line's text is still asserted by the other `ArbiterStall` rows, so the check is not loosened.

**Findings**

- **LOW — consistency** — `internal/dobbyengine/severe_test.go:263` (`TestSevereHalts_ChasePrecedence/AnEndedArbiterStallCoversNoLaterSlowStall`).
  - **Summary:** this row cannot fail on the behaviour its name states.
  - **Why:** the arbiter stall takes the place `stop-Code-Review-4-0` and the later idle stall takes `row-Code-Review-4` (`stallPlace`, `severe.go:507-512`). `coverStall` matches only equal places (`severe.go:382-385`), so the row passes even if an ended arbiter stall stayed in memory chased and unheld.
  - **What it checks instead:** that an idle stall is chased and never posted under `full`. `TestSevereHalts_IdleStall/UnderFullItIsChasedAndNeverPosted` (`runstall_test.go:117`) already covers that.
  - **Fix:** drop the row, since the stop-key half of "an ended stall covers nothing" is pinned by `AnUnsettledHaltCoveredByAnArbiterStallIsChasedOnAwakeTimeOnceItEnds`. Or rework it so the later slow stall shares the ended stall's place.

No throwaway repositories created.

Tool calls:
- Read `newSevereHarness` and `stoppedAt` in `severe_test.go`: my context lacked the harness defaults (history length, place) that decide whether the new rows' stalls share a place.
- Grep'd the test names in `runstall_test.go`: to name the existing test that covers the idle "never posted" behaviour for the redundancy finding.
