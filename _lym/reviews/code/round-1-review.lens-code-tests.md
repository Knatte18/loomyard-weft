```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, find the test that pins it.

**Per critical behaviour, the test that pins it:**

1. **Reading a session's states as a death in an API-error stall** (`apiErrorStallBeforeDeath`). Pinned by `TestAPIErrorStallBeforeDeath` (`internal/shuttleengine/waitshadow_test.go`, diff 004 lines 128–158).
   - Its rows: the issue's trace, unknown between the stall and the death, the loop seeing the death first, a new turn after the stall, a no-output stall, only dead, and no states.
   - Expected values are literals.
2. **`finalize` putting the stall on a died run's Result** (`internal/shuttleengine/wait.go:2093-2098`): `DeathCause`/`APIError` set when the outcome is died, the run was not stopped and the stall reader says yes. **None.**
   - No test drives a run through `Wait`/`finalize` into a died outcome after an API-error stall and checks `Result.DeathCause` or `Result.APIError`.
   - No test checks that a run its own `Stop` ended gets no death cause.
   - This wiring is the defect the issue reported: the cause was dropped before it reached the Result.
3. **The chair mapping: a died chair in an API-error stall wraps both sentinels and names the error.** Pinned by the new row in `TestMultiLLMProducer_MapsTheLeadResult` (diff 001 lines 95–101).
   - It checks the full error text as a literal, and `errors.Is` for both `ErrAgentDied` and `ErrAgentDiedOnAPIError`.
4. **The writer-seat mapping: a writer that died in an API-error stall wraps both sentinels.** Pinned by the new row in `TestMultiLLMProducer_MapsAWriterThatEndedTheStep` (diff 001 lines 129–137), with the same `errors.Is` checks.
5. **`shedtransient.Class` mapping `ErrAgentDiedOnAPIError` to `agent-api-error`.** Pinned by the new row in `TestClassAndMark` (diff 003 lines 43 and 51).
   - The input is built by hand, not by calling `diedError`, so the test is not tautological.
6. **`agent-api-error` not being driver-bounded,** which is what makes the step loop re-step it once. **None.**
   - Only `internal/shedverbs/loop_test.go:1034` uses `DriverBounded`, as a function value; no test asserts its answer for the new class.
   - This is a single key, so under the rubric it is no finding.

The diff adds no narrow test that one broad test could hold. `TestAPIErrorStallBeforeDeath` is a cheap tier-0 table test of the stall reader's corners, and no public-surface test already covers it.

**Findings:**

- **MEDIUM, design.** Location: `internal/shuttleengine/wait.go:2093-2098`.
  - **Summary:** no test catches a break in `finalize` carrying the API-error stall onto a died run's Result, which is the behaviour this fix restores. The stall reader is tested on its own, but if the `finalize` hook were removed, or its `outcome == OutcomeDied && !stopped` guard got wrong, every test would still pass.
  - **Evidence:**
    - `internal/shuttleengine/wait.go:2093-2098` is the hook.
    - A grep of `*_test.go` for `DeathCause` finds no test outside the producer tests, which build the Result by hand (diff 001 lines 97 and 131–133).
    - `TestWait_LogsSessionStateBesideItsClassification` (`internal/shuttleengine/waitshadow_test.go:99-168`) already scripts an API-error stall: its row "an API-error marker that lands after its turn end was folded…" reads `idle-stalled/api-error held`. It also has a row for a dead reading.
  - **Fix:** add a row to that test, or to the existing died-outcome Wait test, that scripts an API-error stall followed by the strand dying, and checks `Result.DeathCause == "api-error"` and `Result.APIError` as literals.

Tool calls:
1. Grepped `*_test.go` for `DeathCause`, `ErrAgentDiedOnAPIError`, `DriverBounded` and `TransientAgentAPIError`, and read the head of `TestWait_LogsSessionStateBesideItsClassification`. My context did not show which existing tests cover these symbols, or the broad Wait-driven shadow test.
2. Read `internal/shuttleengine/waitshadow_test.go:169-280`, the rest of that test's rows and its drive. I needed to judge whether a broad test could hold the uncovered `finalize` behaviour.

I created no throwaway repositories.
