```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests or gaps.

**Per critical behaviour, the test that pins it**

1. **A start whose spec sets `ResumeSessionID` (the orch, PR-Review and sampler path) gets no carry-over block in its prompt and sends no notice.** This is the bug the diff fixes.
   - Pinned by the new row "a start that resumes a session records the carried instructions but its prompt carries none" in `TestStart_CarriesOverOperatorInstructions` (`internal/shuttleengine/carryover_test.go:90-96`, asserted at 212-226).
   - The row does reach the caller-set path. `resumeInterrupted` declines a spec with `ResumeSessionID` (`crashresume.go:64`), and `resumeFakeEngine` passes `checkResume`.
   - On the pre-diff code the row fails: `freshSpec` got the block and `!resuming` sent the notice.
   - Its expected prompt is the literal "do the task" and its notice count is 0, so neither expectation is derived from the code under test.
2. **The run record of a caller-set resume keeps the carried instructions.** This guards against losing instructions a later fresh start needs.
   - Pinned by the same row's `record.CarriedInstructions` check against the literal `{"from an earlier session", "also fix the README"}` (`carryover_test.go:228-232`).
3. **A later fresh start of the role carries forward a predecessor's recorded `CarriedInstructions`.**
   - Pinned by the existing row "a stopped run of the role carries its own carried and operator instructions" (`carryover_test.go:98-102`).
4. **Shuttle's own interrupted resume gets no block, no notice, and a record that keeps the instructions.** The notice condition changed from `!resuming` to `spec.ResumeSessionID == ""` on the reassigned spec.
   - Pinned by the existing row "a resumed run keeps its carried instructions out of the prompt and tells no one" in `TestStart_ResumesAnInterruptedRunsSession` (`crashresume_test.go:44`, asserted at 99-102 and 117-125).
5. **When an interrupted resume fails and the start retries a fresh session, that fresh session still carries the block and sends the notice.** The diff rewrote the `freshSpec` condition at `run.go:650` and the notice condition at `run.go:679`, and the summary claims this path works "as before".
   - **No test pins it.** `TestStart_FailedResumeRetriesAsAFreshSession` (`crashresume_test.go:134-181`) seeds a predecessor with no `CarriedInstructions` and events of only `"PROMPT:skill load\n"`. It also runs on a plain `fakeEngine`, which has no instruction parser. So `carried` is empty there, and the test expects the retry prompt to be exactly "do the task".
   - If the `run.go:650` gate tested the reassigned spec, or `resume.spec`, the retry would silently drop the operator's instructions. No test would fail.

**Narrow tests:** none. The diff adds a row and a field to the existing broad table test and creates no new test function. `resumingInstructionEngine` is a small test engine that the row needs, so that both turn-start parsing and resume capability are present.

**Findings**

- **LOW, `design`, `internal/shuttleengine/crashresume_test.go:134` (`TestStart_FailedResumeRetriesAsAFreshSession`).** No test pins that a failed interrupted resume, falling back to a fresh session, still carries the carry-over block and the notice.
  - Evidence: `run.go:648-656` gates `freshSpec`'s block on the caller's `ResumeSessionID`; `run.go:686-691` swaps to `freshSpec` on fallback; `crashresume_test.go:143-148` seeds no carried or operator instructions and uses a plain `fakeEngine`.
  - Fix: seed that test's predecessor with `CarriedInstructions` (or `predecessorEvents` plus an instruction-parsing resume engine). Then assert that the retry's prompt carries the block and that exactly one notice is sent.
  - Severity: the lost-instructions break is critical in kind, so this qualifies, but the rubric caps it at MEDIUM. I filed it LOW because the path behaves as it did before this diff and only the gate's form changed.

Tool calls: none. My context already held every file the lens needed.

Throwaway repositories created: none.
