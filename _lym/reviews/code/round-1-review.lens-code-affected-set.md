```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens over the diff `bfe57f8c0..HEAD`.

## Per change, the set found

1. **`RaiseBudgetWayForward` replaced by `ReachedWayForward` and `LiftLimitsStep`; a stall is now a reached limit**
   - Covered: `BudgetReachedError`, `tellReachedBudget`, `budgetNote`, `judgeGoal`, `autoOffText`, the goal spec, `role-beams.md`. No reference to the old name is left.
   - Not covered: the `lym beam start-goal` help (F1), the overview's note-closing clause (F2), the `goal` verb's help (F5).
2. **`WorkRemains` / `[beam drained]` now also waits on the goal**
   - Covered: `pawlengine/deps.go`, `pawlengine/doc.go`, the overview, `role-beams.md`, and the `loomcli` beam-hub test.
   - The other `WorkRemains`, in `loomcore/landrecheck.go`, is fed from `blockers.Empty()` at `pawlwiring.go:514`, so a landing on the operator's word is unaffected.
   - The test stand-ins in `envkit`, `shedrecipe` and `world_test` keep their signature.
   - Not covered: the doc comment of `noticeDrain` (F3).
3. **New refusal `checkWaitingNotes` in the write section**
   - Covered: `boardengine/doc.go`, the triage spec, the goal spec.
   - Not covered: the doc comment that lists each refusal of the write section (F4).
   - The triage-agent stencil (`beam-template-triage-agent.md:41-48`) sends any refusal it does not name to escalation, so it stays right.
4. **`goal_need` key**
   - Covered: upsert keys and `Use` line, `BriefTask`, text list, replay table, action guard and its test row, event values, the run-lock comment, the clone and the docs.
   - The browser view packages (`hubview`, `viewcli`, `hubboard`) read none of the sibling fields, so nothing is missing there.
5. **`goal_evaluations` key**
   - Covered: task field, clone, `keepGoalFacts`, normalisation, approval reset, replay join with its test, docs.
6. **`WaitsForGoal` in triage**
   - Covered: `covered`, `sweepCandidates`, `StartLeavesOut`, `dobbyengine/doc.go`, the overview, the triage test.
7. **`evaluation` run profile**
   - Covered: template, package doc, constants, picklist help, entry-types spec, overview, both profile-name tests, `driverRunMatcher`, `role-triage.md`.
   - `benchPairProfiles` rightly leaves it out, since an evaluation makes no bench pair.
   - The `README.md:122` row names `groundwork` only as an example, so it is not stale.
8. **`lym board answer-goal`, and new keys in `lym board goal`**
   - Covered: package doc, payload table test, `verbs_test`, overview, goal spec, evaluation spec.
   - No shell guard, orch role or plugin text lists the sibling goal verbs, so none needed an entry.
9. **New spec `board-policy-evaluation-spec`**
   - Covered: registry, name constant, both registry tests, policy topic, `board-policy` heddle entry, glossary.
10. **Evaluation filing at every autonomy level**
    - Covered: `dobbyengine/doc.go`, the `startReady` comment, the overview.
    - No PATTERN entry or background names the precedent, `FileRecurring`, so none became stale.
    - Not covered: a hub whose board vocabulary lacks the label the filing uses (F6).
11. **An evaluation lands empty**
    - `orch-role.md:314` tells the orch to read the description and file its findings. The goal spec overrides that for evaluations, so it is covered.
12. **PATTERN changes**: none are declared and none are in the diff. **Commit messages**: no trailers, and no claim that needs figures. The entry fixes no bug, so no `Root-Cause:` is due.

## Findings

- **F1. LOW, consistency, `internal/beamcli/startgoal.go:285`.**
  The `start-goal` help still says "Once the operator has raised the limit, run the verb again."
  After a stall no limit can be raised: only withdrawing and approving the goal afresh lets the work go on.
  The diff made this same correction in `goalautonomy.go`, `role-beams.md` and the goal spec, but missed the verb's own help.
  Fix: say "once the work may go on", as the other texts do.
  Evidence: `internal/beamcli/startgoal.go:284-285`; `LiftLimitsStep` in `internal/boardengine/goalbudget.go`.

- **F2. LOW, consistency, `docs/overview.md:1369`.**
  The paragraph now covers a stall, but its next sentence still says lym closes the user note "once the limit is raised".
  For a stall, the note closes on a new approval or a withdrawal.
  Fix: say it closes once nothing holds the work back.
  Evidence: `docs/overview.md:1367-1369`; `tellReachedBudgets` in `internal/dobbyengine/reachedbudget.go`.

- **F3. LOW, consistency, `internal/pawlengine/beamawait.go:275`.**
  The doc comment of `noticeDrain` defines done work as commits beyond the parent with no member or child pair left.
  It says only a member that opens again removes the marker.
  An approved goal that still has work now holds the notice back and removes the marker too.
  The diff updated `deps.go` and `doc.go` in the same package, but not this comment.
  Evidence: `internal/pawlengine/beamawait.go:275-282`; `goalWorkGoes` in `internal/loomcli/pawlwiring.go`.

- **F4. NIT, consistency, `internal/boardengine/board.go` (doc of `boardCriticalSectionRollingBack`).**
  The comment lists each refusal the section makes, including the goal, park and recur ones.
  The new call to `checkWaitingNotes` is not in the list.
  Evidence: `internal/boardengine/board.go`, the comment line "It keeps the facts of each project's goal…" and the new call after `checkGoalChanges`.

- **F5. NIT, consistency, `internal/boardcli/goal.go` (`goal` help).**
  The help says `"reached"` "names each limit that is used up".
  It can now also hold `evaluations_without_progress`, which is no budget limit and which the help never names.
  The final report is written from this output, so the value should be named.
  Evidence: the `goal` help text and `printGoal`'s loop over `UsedUpLimits`, both in `internal/boardcli/goal.go`.

- **F6. LOW, design, `internal/boardengine/goalround.go:157`.**
  The filing always gives the task the type label `research`, but type labels are the hub's own setting in `board.yaml`, and `research` is only in the default list.
  On a hub that dropped it, validation refuses every filing.
  The dobby then only logs a warning, no evaluation ever comes, and `[beam drained]` stays held back until a limit is used up.
  The new test had to add the label to its own config for the filing to pass.
  `internal/reviewtask/file.go:190` uses the same label the same way, so there is precedent, but there it does not hold a whole project.
  Evidence: `internal/boardengine/labels.go:69`, `internal/boardengine/template.yaml` (`types`), `internal/boardengine/goalevaluation_test.go:111`, `fileEvaluations` in `internal/dobbyengine/goalevaluation.go`.

Outside my lens, for the handler: `workWaits` counts any open Sketch, also one marked `can_wait`. `checkWaitingNotes` refuses everyone but the operator to promote such a Sketch. The two together can hold back every evaluation.

## Tool calls (5 of 6)

1. Search for text naming the darn-only profiles, uses of the type-label constants, and the default board vocabulary: my context held only the diff's own hits.
2. Search for reached-limit and drained-beam wording across code, docs and specs: my context held only the changed sites.
3. Search for files naming the sibling goal verbs and `triage_skip`, and for the triage texts: to find lists the new verb and field should join.
4. Read the triage-agent stencil's refusal rules, the `start-goal` help and `beamcli/doc.go`, and searched the profile reconcile, view packages and PATTERN files: none of these were in the manifest. Whether the reconcile adds a new profile to an existing hub's file stayed unsettled.
5. Search for the `FileRecurring` wiring, a profile reconcile file and a live hub's type labels: to check the precedent and F6. No reconcile file exists under `internal/runprofile`, and the one `board.yaml` it showed holds `research`.

I created no throwaway repository.
