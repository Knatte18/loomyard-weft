Task: check the correctness of the fix-round changes (F1, F5, F2, F3) through the fix-code-correctness lens.

no findings

- **F1/F5 `copyHub` and `copyRegistered`:** each now returns `hubforge.CopyHub(t, shape)` or `hubforge.CopyRegistered(t, registration)`, so the signatures are unchanged and every call site still holds. The unused imports are gone, and the tier1 package run reported 1310 passed and 0 failed. No test here relied on the removed stamp.
- **F2 new `DobbyRuns` row:**
  - A concrete run: the live entry has scope `subject` and a zero `GraceEnd`, so `CoverageOf("subject", time.Now())` reports covered, with `PausedAt` 2026-11-16T08:00:00Z and a non-empty hold reason. Those match the row's `covered`, `pausedSince` and `pauseHold`.
  - The other rows leave `pausePath` without a file, so their new reading fields stay at the zero value.
  - The red-check broke the coverage read to `record.CoverageOf("other-"+slug, now)`, and the new row and its parent test failed.
- **F3 counting row:** `ARunThatHoldsASlotCounts` expects `OtherRuns: 1`, and the other rows keep the zero value of `otherRuns`, so their expectation stays `{MaxRuns: 8}`. The red-check set `OtherRuns: 0` in `HubSlots`, and only that row failed.

No throwaway repositories were created, and I made no further tool calls.
