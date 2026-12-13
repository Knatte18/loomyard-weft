```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1 change set.

**MEDIUM: a hand-on drops a remaining note's wait on a task the agent already made.**

- **Changed text:** `internal/dobbyengine/triageagent.go`, `triageHandOnLine`, the `agent.Releases && len(made) > 0` block.
- **Concrete case:** `alpha` (older) and `beta` (newer) share the module label `board`, and `orchReleases` is true. The agent makes `alpha` into a task, leaves `beta` and escalates. `agent.Waits["beta"]` holds ", waits on the task made from `alpha`".
- **What the line says:** `triageLine(agent.Level, listed, ...)` recomputes `beta`'s waits over the notes still covered. `alpha` is now a task, so it is not among them, and `beta`'s item names no wait. `ModuleWaits` does not name it either, since `alpha`'s task is a draft.
- **Lost wait:** the new block appends stored waits only for `made` and `removed` slugs. `Waits["beta"]` is never printed, while the same line asks the orch to release both tasks in one step.
- **Consequence:** if the orch releases `beta`'s task first, nothing orders it against `alpha`'s. The role rule about tasks "released since the line was sent" helps only when `alpha`'s is released first.
- **Reverse direction:** an agent-made task waiting on a remaining older note keeps its wait.
- **Test gap:** the escalate row in `TestTriageAgent` leaves no listed note on the board, so it cannot see this.

Nothing else found in the settle branch, `triageTasksMade`, `noteWaits` or the state round trip.

The escalate row's new `prefix` assertion ("no listed note is left to bundle; ") was added after the red-check and was not red-checked itself. The earlier failing output shows the old line did not have that prefix.

No further tool calls made, and no throwaway repository created.
