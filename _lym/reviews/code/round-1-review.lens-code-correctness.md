```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed branches in `internal/shuttleengine`.

**List: each function or branch, the case run, and the verdict**

- `Runner.start`, block condition at `run.go:650` (`len(carried) > 0 && spec.ResumeSessionID == ""`, read on the caller's spec):
  - Fresh start, carried `["a"]`, no resume: `freshSpec` gets the block, `resuming` is false, so `spec = freshSpec` and the prompt carries the block. Correct.
  - Carried nil or empty: no block, whatever the resume state. Correct.
  - Caller sets `ResumeSessionID: "s"`: `resumeInterrupted` declines (`crashresume.go:64`), so `spec = freshSpec` with no block, and it resumes `"s"`. Correct; this is the fix.
  - Shuttle's own interrupted resume, caller spec with empty `ResumeSessionID`: `freshSpec` keeps the block for the fallback. `spec = resume.spec`, built from the caller's spec, so its prompt is `interruptedResumePreamble + prompt` with no block. Correct and unchanged from before the diff.
- `Runner.start`, notice condition at `run.go:679` (read on the reassigned `spec`):
  - Fresh start that succeeds: `ResumeSessionID` is empty, so one notice is sent, and the prompt carried the block. They agree.
  - Interrupted resume that succeeds: `spec.ResumeSessionID` is the predecessor's session, so no notice is sent and the prompt has no block. This matches the old `!resuming` gate.
  - Interrupted resume whose first attempt dies, with a retryable fallback (`run.go:684-689`): `spec = freshSpec`, `ResumeSessionID` is empty, so a notice is sent and the retry's prompt carries the block. They agree.
  - Interrupted resume that fails and cannot be retried, or has used its last attempt: start returns the error before the notice, so nothing is sent and no session runs. Consistent.
  - Caller-set resume, including each retry, since the caller's spec keeps `ResumeSessionID`: no block and no notice on every attempt. They agree.
- `launch` record write (`run.go:796`, `CarriedInstructions: carried`), unchanged by the diff and checked against its new doc text:
  - Caller-set resume that succeeds: the record keeps the carried list. This matches the doc claim and the new test row.
  - Caller-set resume whose launch tears down: the torn-down run's record holds `carried` and a died outcome, so `unfinished` holds (`carryover.go:125`). A later start's `carriedInstructions` folds that record's `CarriedInstructions` back in (`carryover.go:184`). The claim "a later fresh start carries them again" holds.
- The test's `carriedIntoPrompt` (`carryover_test.go:63` in the diff):
  - New row, with a resume and a non-empty `want`: expects the prompt `"do the task"` as given, zero notices, and the record equal to the `want` literal. Matches the code.
  - Existing rows have an empty `resumeSessionID`, so their expectations are unchanged.
  - Before the fix, the block and the notice reached the resumed prompt, so the row fails there.

**Findings**

None. Every changed branch gives agreeing results for the prompt block, the notice and the run record, on every path I ran: caller-set resume, interrupted resume, the fresh fallback after a failed resume, a plain fresh start, a retried caller-set resume, and empty carried.

Outside my lens, for the handler: a resumed run's record now re-keeps the whole carried chain. So the first later fresh start of the role, such as the orch's launch after `ErrNoTranscript`, still puts every instruction typed across the chain into its prompt. That is the flood the board entry describes, deferred to the fresh-launch path. The summary declares it as a design decision.

Tool calls: none. Every input above came from the context already read. I created no throwaway repositories.
