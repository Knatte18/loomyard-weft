```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: checked each refusal, next step, row and test the fix added for reachability and progress.

1. **MEDIUM.** D8 Triage bound: the new worktree-level refusal comes with no way forward, and it hides the halts way forward that the fix kept.
   - Changed text: "it refuses where the worktree's own level does not run the module, so an orch at `halts` cannot start the agent over the notes of a project at `full`". The same bullet then says "It refuses only when no note is left, so an orch or the operator who calls it at `halts`, where every note's cell fails, gets a refusal whose way forward is to take the notes to tasks by hand."
   - Evidence: the worktree-level check runs ahead of the per-note leave-outs. At a worktree at `halts`, every caller gets the worktree-level refusal first, and that refusal names no way forward.
   - The no-note-left refusal, which carries "take the notes to tasks by hand", can now be reached only at a worktree at `full` whose listed notes all have cells that fail, such as a project at `halts`. So the "at `halts`" sentence describes a refusal that a caller at `halts` never gets.
   - Needed: the worktree-level refusal needs its own way forward, which is to put the notes to the operator, matching D7's new run-relay instruction. The no-note-left sentence should then name the case where it is reached.

2. **LOW.** D8 Triage, rule (1) of "The record has an end": who mails the past-deadline hand-on, and how the dobby learns that it was mailed, is not said.
   - Changed text: "the dobby ends the agent, owes the line's hand-on and mails it once. Once it is mailed, the notes enter the triage memory and the record is removed". Rule (2) adds: "A hand-on already mailed is marked on the record".
   - Evidence: D7 says the dobby hands a triage agent's conclusion and its hand-ons to the module, and the module mails the orch. At `full`, the step that removes the record therefore depends on the outcome of the module's hand-over, while rule (1) reads as if the dobby mails it itself.
   - Needed: state that "mailed" here is the hand-over outcome "mailed to the orch" from D7, or the run relay's mail while the module does not run. As written, the removal step has no stated trigger at `full`.

The intake leave-out path checks out: when every open issue is left out, `lym board intake start` returns Ok with no start (`internal/boardcli/intakestart.go:143-145`). That ends in progress, not a refusal that D6 would mail every interval.

Outside my lens: in D10's worktree drift carry, the marker is written only "together with" a drop. A worktree that holds no `false` at the first walk would get no marker. A `false` the operator sets there later would then be dropped by a later walk, which goes against "a `false` set later is a choice to keep".

Tool calls:
- Read `internal/boardcli/intakestart.go:100-150` to see what the verb does when every issue is left out. My context held only grep lines, not that branch.

No throwaway repositories created.
