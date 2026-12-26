```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff to the points under `## Goal`. The record holds no `Added after Discussion` entries.

**Decisions and the changes that build them**
- G1, own beam with a dobby and orch that run: C1, C2.
- G2, auto on for that beam alone: C3.
- G3, whether the end goes through a pull request, as set for the project: C5.
- B1, refuse a goal the operator has not approved: C1 (`judgeGoal`).
- B2, the approval turns auto on and no agent does it another way: C1 (`refuseAgentOverSetOff`), C3.
- B3, auto off when the goal is reached or a limit ends the work: C4 builds the limit half. **No change builds the "goal is reached" half.**
- B4, a step that stops halfway can be run again: C1.
- B5, the beam lands only on the operator's approval:
  - With a pull request, C5 builds it.
  - Without one, no change was needed. The existing rule in `contracts/orchrole/role-beams.md` ("`lym beam ready <slug>` waits for the operator's word to land") covers it. That rule is prose: `readyCmd` in `internal/beamcli/cli.go` checks no caller, while `land` does.

**Changes and what they trace to**
- C1, the `start-goal` verb, its wiring, doc, tests and integration row: G1, B1, B2, B4. Refusing a reached budget follows from B3.
- C2, `createDeps.Verb` and `SelfDriven`, the `judgeCreate` split, `OwnerRequest.SelfDriven` and the `planOwnerWrite` branch: G1. The verb-name parameter in the `create` refusals is forced by C1.
- C3, `selfDrivenGoalRuns` and the `writeNewBeamSettings` change, with the pawlengine docs and the test: G2, B2.
- C4, `goalautonomy.go`, `TurnAutoOff`, `State.GoalWork`, `TaskView.GoalStands` and the notice and note text: B3, limit half. Auto off on a withdrawn approval is not in B3's words, but it follows from B2, since the approval is what turns auto on.
- C5, the `end_pull_request` field, its replay, event and action-entry handling, `lym board goal` output, `TaskSettingPlace.EndPullRequest` and `LookupPullRequest`: G3, B5. The guard on the field after approval follows from the same points.
- C6, `role-beams.md`, `board-policy-goal-spec.md`, `overview.md`, `glossary.md`, `PATTERN-config-layers.md` and the package docs: forced by C1 to C5.
- C7, the shortened `"lane"` help line in `internal/boardcli/cli.go`: traces to no decision. It looks forced by C5's longer help text, since `cmd/lym/clitree_test.go:284` caps the length of `Long`. I did not measure the length. Not a finding.

No change is unrequested scope.

**Findings**
1. MEDIUM, class `scope`, `internal/dobbyengine/goalautonomy.go:30` (diff piece 009, lines 35-44).
   - **Summary:** auto does not go off when the goal is reached, although the Goal says "Auto goes off for the beam when the goal is reached or a limit ends the work."
   - **Evidence in the code:** `goalWorkOf` knows two ends, an approval that no longer stands and a reached budget. A project whose checks are all met stays `going`, so auto stays on until a limit is reached or the project is done.
   - **The writer says so too:** `_lym/landing/summary.md:38`, "Nothing on the board records that a goal is reached, so auto does not go off for that yet."
   - **Fixing it here:** the sibling board entry `goal-evaluation` owns the rule that settles "The goal is reached when every must has passed, and every should has passed or is accepted as good enough." This branch therefore has no signal to read. The fix is either a parent ruling that moves this half to `goal-evaluation`, or a recorded signal built here. The record has no entry that drops it, so the gap stands against the Goal.

**Tool calls**
1. Grep of `internal/stopclass`, plus reads of `role-beams.md` lines 76-100 and `readyCmd`: who may flag a beam ready with auto on, which my context lacked.
2. Grep for a help-length cap and `lym board get goal-evaluation`: whether the `lane` edit is forced, and whether the "goal is reached" half belongs to a sibling entry. My context held neither.

I created no throwaway repositories.
