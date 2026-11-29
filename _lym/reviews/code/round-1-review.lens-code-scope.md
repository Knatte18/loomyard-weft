```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and report any change with no goal point or any goal point with no change.

**Decisions.** This record has only a decision record. It has no `Added after Discussion` entries, so the goal points come from the board entry's `## Idea`:
- **G1:** record facts and a `settle:` line on the refused-attempt hand-back, and count an `Awaiting` escalation through its settle record.
- **G2:** hand an unreadable-facts stop back with an explicit class and the usual stamp, and count it as a halt at its row.
- **G3:** with an unreadable stop record, derive the identity from what the run state still holds, or refuse to open a new one and hand back naming the unreadable record.

**Per change:**
- **C1** — conditional `closeStop` in `run` plus `handBackRefusedAttempt` (`drive.go:318-335`, `:352-354`, `:377-392`). Traces to G1. The rule text that quotes `refusal.Error` is part of the same change.
- **C2** — `escalationHandedOn` becomes `haltHandedBack`, which accepts every class `countsAsHalt` admits (`stopcount.go:33`, `:52-63`, and the `CountAtRow` doc at `:16-17`). Traces to G2's "count it as a halt at its row", and to G1's `Awaiting` counting.
- **C3** — `trackUnreadableFacts` and its call in `settleStop` (`stopidentity.go:208-217`, `drive.go:400`). Traces to G2.
- **C4** — `openFoundStop` takes the identity from the newest settle record through `settledStopAt` (`stopidentity.go:171-206`). Traces to G3 (derive). The fallback that opens a new identity when no settle record names the stop has no goal point; see finding 1.
- **C5** — doc changes in `doc.go:81-100`, the `Deps.StopRecord` comment (`drive.go:174`) and the `openFoundStop` doc (`stopidentity.go:155-162`). Forced by C1–C4.
- **C6** — tests: `TestCountAtRow` row, `TestGoDriver_HandBackClassOfAStop` row, `TestGoDriver_RefusedArbiterAttemptKeepsTheEscalation`, and the `TestGoDriver_BrokenHaltStores` rows and `settle` field. Forced by C1–C4.

**Per decision:**
- G1: built by C1 and C2.
- G2: built by C3 and C2.
- G3: built by C4. Its "refuse and hand back naming the unreadable record" option is not taken; derive is chosen, and the fallback goes beyond both options (finding 1).

**Findings:**

1. **LOW / scope** — `internal/sheddriver/stopidentity.go:176-190`
   - **Summary:** with an unreadable stop record and no settle record naming the stop, `openFoundStop` now opens a fresh identity and writes an `opened` settle record. That counts the found stop as an extra halt, and the existing row's `halts_at_row` goes from 1 to 2.
   - **Why it is a finding:** G3 allows only two things — derive the identity from the run state, or refuse to open a new one and hand back naming the unreadable record. When the run state names no identity, the diff does the very thing the refuse option rules out.
   - **What still holds:** the double count G3 targets does not come back, since nothing counted that stop before. The change description states the fallback as a design decision, but the answer key does not license it, and no hand-back ever names the unreadable record.
   - **Evidence:** `stopidentity.go:188-190`; the `TestGoDriver_BrokenHaltStores` row at `stopidentity_test.go:511-514`; decision record `## Goal` Idea 3.

Tool calls: none.
