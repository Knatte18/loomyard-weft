```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's hunks to the Goal points of the decision record.

**Decisions** (from the board entry under `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** the reconcile notice (`operatorStepLine` in `internal/dobbyengine/autonomyfold.go`) must tell the prime orch that both autonomy levels now post the operator-step user note. Until now it named only the hold and the Slack post.
- **Context only, not a separate decision:** the arbiter's ruling on F6 left this gap outside the earlier run.

**Changes in the diff** (one commit, one hunk):
- **C1** (`internal/dobbyengine/autonomyfold.go:165-168`): extends `operatorStepLine` to say the run relay files one user note on the board, naming the step and the commands that close the note, lift the hold and resume the run. It traces to G1.

**Per change:** C1 traces to G1.

**Per decision:** G1 is built by C1. The line's opening "at both levels" covers the Goal's "both autonomy levels".

**Forced edits checked:** no other text still names only the hold and the Slack post, so the diff misses no forced edit.
- `contracts/orchrole/orch-role.md:201` already names the user note.
- `docs/overview.md:2737-2738`, `internal/relayengine/doc.go:73-74` and `internal/dobbyengine/doc.go:343-344` already describe the note or its commands.
- No test reads `operatorStepLine` (the grep turned up no other use).

**Findings:** none. Every change traces to G1, G1 is built, and the diff adds no unrequested scope.

**Throwaway repositories created:** none.

**Tool calls:** none. My inherited context held everything this lens needed.
