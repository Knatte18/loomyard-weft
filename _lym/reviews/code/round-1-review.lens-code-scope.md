```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

## Decisions and the changes that build them

The record holds no `Added after Discussion` entries.

| Goal point | Built by |
|---|---|
| G1 start: no task runs or waits, no needed note open | `goalround.go` (`RoundOf`, `workWaits`, `newSinceEvaluation`), `DobbyTasks`, `fileEvaluations`. It departs from the literal text (finding 5). |
| G2 `[beam drained]` ignores open notes and asks for the landing | `goalWorkGoes` in `pawlwiring.go`, `role-beams.md` |
| G3 ordinary task, shipped brief, no new role | `FileEvaluation`, `evaluationBody`, the `evaluation` profile, `board-policy-evaluation-spec.md` |
| G4 independent, changes no source file | Spec text only (finding 6) |
| G5 each check answered with evidence | `answer-goal`, `RecordEvaluation`, `answersOf` |
| G6 one broad search, later rounds only that list and the checks | `evaluationBody`, spec |
| G7 notes, never tasks | Spec, and the existing `checkTaskCreation` |
| G8 each note marked, only needed ones become tasks before the goal | `goal_need`, `checkWaitingNotes`, triage and sweep exclusions. The marking itself is spec text (finding 7). |
| G9 goal reached | `StandingOf`, `met` |
| G10 regressed check first | `rank`, `Regressed`, the body's order, the result line, goal spec prose |
| G11 two evaluations with no failed-to-passed stop the work | `stalled`, `progressed`, `UsedUpLimits`. It departs from the literal text (finding 4). |
| G12 knock-off for an unreachable must, holding only that part | `Stuck` mark and spec prose only (finding 2) |
| G13 final report | Goal spec, `role-beams.md` step 1, new `lym board goal` keys |
| G14 work then waits for the operator's approval | One line of spec prose (finding 1) |
| G15 a `verify` skill in the goal project's repository; first runnable task writes it, later tasks update it | Goal spec and tasks spec prose, which the agents that make those tasks are not sent to (finding 3) |
| G16 brief names the file; missing or wrong gives a needed note | `verifySkillPath`, `evaluationBody`, evaluation spec |

## Changes and what they trace to

- **Evaluation filing, dobby seam, `EvaluationsTold`:** G1, G3, G10.
- **`goal_evaluations` with replay join, clone and keep-facts:** G5, and forced by it.
- **`goal_need` field, event key, brief and `list --text` output, action refusal:** G8, and forced by it.
- **Triage, sweep, `StartLeavesOut`, triage spec:** G8.
- **`driverRunMatcher` and `role-triage.md` covering the evaluation profile:** forced by G7, since the run files notes in a burst.
- **Stalled limit, `LiftLimitsStep`, budget note and "work may go on" wording:** G11, and forced by it.
- **`boardEntry` extraction in `pawlwiring.go`:** forced by G2.
- **Profile lists, topic list, registry, glossary, overview, package docs:** forced by G3.
- **Trimmed help text in `cli.go`, condensed comments in `store.go` and `dobbyengine/doc.go`:** make room for the new text. No content outside the task is added.
- **`newSinceEvaluation` counting a reworded or new check:** supports G9.

No change is wholly unrequested.

## Findings

1. **MEDIUM, scope.** `internal/dobbyengine/goalautonomy.go`, `goalWorkOf`.
   - Nothing in code makes the work wait once the goal is reached.
   - `goalWorkOf` still returns `going`, so auto stays on, and `StartRefusal` holds starts only for used-up limits. `checkWaitingNotes` even opens up at that point.
   - Unmarked notes, or a needed note for a failed should that was later accepted, can therefore still become tasks and run after the final report. G14 says the work waits for the operator's approval.
   - The only carrier is "start nothing more in the project" in the goal spec, addressed to the orch and not to the triage agent or the dobby.
   - `summary.md` says turning auto off on a reached goal is not part of the change.
   - Evidence: `goalautonomy.go` (`goalWorkOf`), `goalbudget.go` (`StartRefusal`), `board-policy-goal-spec.md` "How the work ends".

2. **MEDIUM, scope.** `internal/boardengine/goalevaluation.go`, `standingOfCheck`.
   - The entry lists the knock-off for an unreachable must under "What code settles from the answers". The code only sets `Stuck` after two failures.
   - Filing the knock-off and holding only that part are left to the orch by spec prose.
   - `summary.md` presents this as a design decision, but no `Added after Discussion` entry supports it.
   - Evidence: `goalevaluation.go:180-196`, `board-policy-goal-spec.md` "The evaluations", last bullet.

3. **MEDIUM, scope.** `contracts/specs/board-policy-goal-spec.md`, "How the program is tried".
   - The rule that the first runnable task writes the `verify` skill, and later tasks update it, reaches only a reader of `lym board policy goal` or `tasks`.
   - In my search, no raddle stencil and no triage text names either topic or the file. The raddle proposal spec does not either. `role-triage.md` names `lym board policy tasks`, but that is the orch's file.
   - The parent project's design has the raddle split make the first round of tasks, so the task that makes the program runnable is likely filed without the instruction.
   - Evidence: grep of `contracts/` for `board policy`, `verify/SKILL` and `skills/verify`; `goal-driven-projects` body, point 5.

4. **LOW, scope.** `internal/boardengine/goalevaluation.go`, `progressed`.
   - G11 counts progress only as a check going from failed to passed. The code also counts a check that passes with no earlier tried answer, such as `not tried` to `passed`, or a reworded or new check.
   - Two evaluations with no failed-to-passed check may therefore not stop the work.
   - The goal spec says "no check went to passed", which rewords the rule without saying it is wider.
   - Evidence: `goalevaluation.go:213-226`.

5. **LOW, scope.** `internal/boardengine/goalround.go`, `workWaits`.
   - G1 starts an evaluation when no task waits and no needed note is open. The code skips entries that are parked or wait on an operator step, needed notes included, so an evaluation can start with a needed note open.
   - G12's "holds only that part" supports this for a knocked-off part. It does not support it for every park or operator wait.
   - Unmarked notes also never hold an evaluation back, though triage may be about to make tasks of them.
   - Evidence: `goalround.go:95-117`.

6. **LOW, scope.** `internal/runprofile/template.yaml`, `evaluation`.
   - "Changes no source file" rests on the instruction alone. The profile turns Code-Review off (`max_bounces: 0`), so an evaluator's commit would land unreviewed.
   - The comparable `groundwork` profile has a stop for a branch that holds a change; this one has none.
   - `summary.md` admits that no guard enforces it.
   - Evidence: `template.yaml` `evaluation` block, `darn-fragment-dossier.md` ("a branch that holds a change stops the run").

7. **LOW, scope.** `internal/boardengine/goalevaluation.go`, `RecordEvaluation` and `findingsOf`.
   - G8 says each note is marked. An evaluator's unmarked note is accepted silently and left out of `Findings`.
   - Later evaluations then never retest it, it does not hold the next evaluation back, and it can become a task at once.
   - Evidence: `goalevaluation.go:299-308`, `goalround.go:102`.

## Tool calls

1. Grep of `contracts/`, `internal/` and `docs/` for `board policy`, `goal_need` and the verify skill path. My context lacked which stencils send the raddle and triage agents to the goal policy.

No throwaway repositories were created.
