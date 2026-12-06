```yaml
lens: code-scope
outcome: reported
```

Task: map the diff's changes to the goal points in the decision record (code-scope lens).

**Decisions (decision record alone; there are no `Added after Discussion` entries)**
- G1, from Goal › Idea: a start whose spec resumes a session carries over no operator instructions, whoever set `ResumeSessionID`. Built by C1, with C2 and C3 forced by it.
- Goal › Seen and Goal › Cause describe the incident and its cause. They ask for no change of their own, and C1 removes the cause they name.

**Changes**
- **C1** — `internal/shuttleengine/run.go:648-652` and `run.go:679`. The carry-over block is appended only when the caller's spec has an empty `ResumeSessionID`. The notice is sent only when the launched spec has an empty `ResumeSessionID`. Traces to G1.
- **C2** — `internal/shuttleengine/carryover_test.go:37-44`, `:86-96`, `:193-197`, `:212` and `:220-235`. Adds the `resumingInstructionEngine` type, the `resumeSessionID` field and the resumed-start row, and gates `carriedIntoPrompt`. Forced by C1, since it is the test of C1.
- **C3** — doc comments. Covers `doc.go:300-302`, the `launch` doc at `run.go:713`, the `Run.CarriedInstructions` doc at `run.go:1210-1211` and the `RunState.CarriedInstructions` field doc at `rundir.go:178`. Forced by C1, because the old wording ("instructions that spec's prompt carries over", "the run's prompt carried over") became stale.

**Findings**

None.

The diff never changes what the resumed run's record keeps, `RunState.CarriedInstructions`. `launch` already wrote `carried` to the record for every start, interrupted resumes included (`run.go:796`, `crashresume_test.go:120`). C1 and C3 only gate and document the prompt and the notice. So keeping the record adds no unrequested scope. G1's "carries over no operator instructions" reads, through its own reason ("the session already has them"), as the prompt carry-over, and C1 builds that. Every change traces to G1 or is forced by it, and G1 has a change that builds it.

Tool calls: none; my inherited context covered everything. I created no throwaway repositories.
