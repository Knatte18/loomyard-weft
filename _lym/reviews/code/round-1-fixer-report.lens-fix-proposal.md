```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out as proposed.

No finding for F3, F4, F6, F7, F8, F10, F12, F13 or F14: I built no breaking case from the code in context.

1. **MEDIUM. `internal/boardengine/motifreason.go`, the run-agent `otherWay` text (F5): a run agent editing an existing task is told to "leave it a note", which it cannot do.**
   - The task-creation guard stops a run agent making tasks (the triage strand excepted), so this refusal mostly meets one editing an existing task.
   - The new test row "a run agent moves a bug task to motif with no reason" is that case: `fix` is already a task.
   - The step that works there is to leave the recipe as it stands and report to the orch. "Leave it a note" fits only a write that would turn a note into a task.

2. **LOW. `motifreason.go`, the widened run-agent reason refusal (F9): its way forward does not fit a clear.**
   - A run agent moving `reasoned` to darn with `"motif_reason": ""` is told to leave the slug out of the write and report that it "needs a Discussion, with your reason".
   - The agent claimed no such thing. The step that works is to drop `motif_reason` from the payload and keep the rest of the write.
   - The proposal changed the refused verb phrase ("set, change or clear") and left this way forward unchanged.

3. **LOW. `internal/dobbyengine/triageagent.go`, darn text "A note whose profile is another is left a note and reported `waits`" (F1): some notes now have no route to a task.**
   - `lym board entry-types` gives a `research` note profile `research` or `driver`, and lists `speed` for a trivial change and `docs` for documentation.
   - A `research` note whose `research-note` cell override reads lym reaches the agent. It used to become a `light` darn task. Now it is reported `waits` on every sweep, and nothing asks the orch to take it.
   - `contracts/specs/beam-triage-spec.md` speaks only of a note needing "more than" `light` or `solid`, and `speed` and `docs` are not more.
   - Its triage-agent section escalates only the Discussion case.

4. **LOW. `internal/dobbyengine/doc.go`, "The grouping, the notes left out and the profiles are not in its prompt's own text" (F11): the prompt's own text still names profiles.** The darn write in `triageAgentWrites` says "where that is `light` or `solid`" and also words the single-note and bundle writes.

Tool calls:
- `cat contracts/specs/*entry-type*.md`: the rule set F1 points the agent at was not in my context.
