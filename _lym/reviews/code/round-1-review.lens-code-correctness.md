```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the Go code the diff changes. I ran no tests; everything below comes from stepping through the code.

**Functions and branches, with the case I ran**

1. `checkMotifReasons`
   - Nil or empty `loaded` and `after`: returns nil. Correct.
   - New bug task on `motif` with no reason (`existed` false): refused. Correct.
   - Whitespace-only reason: trimmed to empty by `normalizeTask`, then refused. Correct.
   - Legacy task lacking a reason before and after the write: passes. Correct.
   - Rename of a legacy task: `loaded` is renamed first, so `prior` matches. Correct.
   - Kind change from note to task, or relabel from `feature` to `bug` on `motif`: refused. Correct.
   - Empty recipe with `default_recipe: motif`: refused. A later change of the default does not block existing tasks. Correct.
   - Run agent sets or changes a reason: refused. Correct.
   - Run agent clears a reason: passes when the entry is not a bug or enhancement motif task. Incorrect against its docs (finding 5).
   - Agent session with a two-segment name, such as `ly:intake`: not refused. Incorrect (finding 2).
   - Triage strand relabels `bug` to `feature` in the same write: passes. Incorrect (finding 1).
   - Run agent writes `motif` with no reason: refused, but the way forward is one it cannot take. Incorrect (finding 4).
2. `lacksMotifReason`
   - Note, project, Sketch and raddle task: false. Both labels on one task: true. Correct.
3. `checkMotifReasons` reached from each write path
   - Upsert, batch, promote, merge, status, Sketch making and raddle filing: correct.
   - Recurring filing: the reason is dropped, so the filing is refused. Incorrect (finding 3).
   - A refusal comes before `store.Save`, so no state is left behind. Correct.
4. `normalizeTask`, `ApplyPatch` and `NewTask` with `motif_reason`
   - `""` and null clear it, and a number gives an unmarshal error. Correct.
5. `replayFields` row
   - A change on one side merges. Correct.
   - The new field is also seen by `changedFields`, so the triage strand's create and skip writes refuse it. Correct.
   - `judgeIntakeAdd` does not list it. Incorrect (finding 2).
6. `specverb.Command`
   - `hubPath` error, missing spec file and failed write each print the JSON error and return 1. Correct.
   - Aborted pre-run: `WrapRunCtx` returns before the body runs. Correct.
7. `hubOfCwd`
   - Cwd error and an unresolvable cwd are both returned. Correct.
8. `pickListCommands`
   - `config`, `profiles` and `location` are read when the verb runs. Nil location under `--board-path` is refused. Nil label lists print `[]`. Correct.
9. Specs registry entries
   - Both names resolve to embedded bytes. Correct.

**Findings**

1. **MEDIUM, design**, `internal/boardengine/motifreason.go:35`, with `internal/boardengine/triageguard_test.go:143`
   - Summary: the triage agent can avoid the refusal by relabelling the note in the same create write.
   - The check reads only the labels after the write, and `judgeTriageCreate` lets a create write change `labels` (`triageguard.go`, the case listing `"kind", "body", "labels", "recipe", "profile", "status"`).
   - Case: listed bug note `kept`, upserted with `labels: ["feature"]` and `recipe: "motif"`. `lacksMotifReason` is false, so it becomes a motif task with no reason.
   - The changed test row `MotifTaskOfAListedFeatureNote` pins exactly this. `kept` is seeded as a `bug` note (`triageguard_test.go:37-49`), so the row's name is also wrong.
   - Fix: for a run's agent, also judge the labels the entry held before the write. Seed a real feature note for the passing row.

2. **MEDIUM, design**, `internal/boardengine/motifreason.go:26`
   - Summary: agents lym starts under the prime can state a `motif_reason`.
   - `IsRunAgentSession` needs a slug in the strand name (`taskguard.go:17-20`). `agentname.Format` gives the prime's sessions a two-segment name with no slug (`agentname.go:139-153`), such as `ly:intake` or `ly:board-tidy`.
   - Case: `ly:intake` adds a listed note with `motif_reason: "x"`. `checkMotifReasons` passes it, and `judgeIntakeAdd` (`intakeguard.go`, its field list) does not name `motif_reason`. A later promote to `motif` then passes on an agent's reason.
   - The refusal's own text says "only the operator or an orch gives" the reason. The prime's triage strand is still held, by `triageguard.go`'s field list.
   - Fix: judge by `isOperatorOrOrchSession`, as `checkParkChanges` does, and add the field to `judgeIntakeAdd`.

3. **MEDIUM, design**, `internal/boardengine/recur.go`, `recurringTaskFields`
   - Summary: a recurring bug or enhancement note on `motif` can never file its task, even with a stated reason.
   - The function copies labels and recipe but not `motif_reason`. The filed task therefore lacks a reason, and the new check refuses the write.
   - `FileRecurring` leaves such a note owed, so the refusal repeats on later calls. Its way forward names the unfiled slug `<note>-<period>`, so following it would not fix the note.
   - Fix: carry `MotifReason` in `recurringTaskFields`. Consider adding it to `recurGuardedFields`.

4. **LOW, design**, `internal/boardengine/motifreason.go:36-41`
   - Summary: a run's agent that is refused for a missing reason is told to state one, which the board then refuses.
   - Case: the triage strand upserts a bug note with recipe `motif`. The message offers recipe `darn` or `lym board upsert` with `motif_reason`. It never names the route the goal gives, a report to the orch.
   - Fix: when `runAgent` is true, name recipe `darn` or the report to the orch.

5. **LOW, consistency**, `internal/boardengine/motifreason.go:29`
   - Summary: a run's agent can erase the operator's stated reason, against the documented contract.
   - `task.MotifReason != ""` exempts clearing. `task.go:115-116` says no run's agent "sets or changes it", and `boardengine/doc.go` says it "cannot set or change the reason".
   - Case: run agent `ly:other:darn` upserts `motif_reason: ""` on a note that holds one. It passes, and the reason is lost.
   - Fix: refuse any change by such a session to an existing reason.

**Tool calls**

1. `internal/output/summary.go` and `WrapRunCtx`: needed for the terminal and abort paths of the new verbs, which my context lacked.
2. `internal/boardengine/intakeguard.go` and `internal/agentname`: the intake guard's field list and the name format behind `IsRunAgentSession` were not in context.
3. `sessionOf`, the `FileRecurring` caller, `NewTask` and `ApplyPatch`: needed for the session name's source, the retry behaviour and null or wrongly typed values.

I created no throwaway repository.
