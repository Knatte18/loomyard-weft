```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff. I traced each path by reading and ran no tests.

## Functions and branches

| Function or branch | Case run | Result |
|---|---|---|
| `judgeCreate`, `create` | `Machine` or `ReadOwners` fails; a refused entry | correct, as before |
| `createSteps`, `recorded` with `SelfDriven` false | new, root-driven and self-driven beam; no colour | correct, same as before |
| `createSteps`, `recorded` with `SelfDriven` true | new, root-driven here, self-driven here, no owner | correct |
| `createSteps`, live-run branch | run halted before Beam-Up | starts nothing; see F6 |
| `planOwnerWrite`, `SelfDriven` | root-driven here; owned elsewhere; done; non-beam | correct (`lost` for an entry elsewhere) |
| `judgeGoal` | not approved; done; limit reached; nil budget | correct |
| `refuseAgentOverSetOff` | no strand; unmarked; own off; `Marked` fails; level unreadable | unreadable level wrong (F2); `Marked` error bare (F7) |
| `startGoal`, not marked | Beam-Up marks the pair around the board write | wrong (F1) |
| `startGoal`, marked | auto write fails; bring-up fails; limit reached during the steps | first two correct; third wrong (F3) |
| `hubStartGoalDeps.Project`, `Marked` | slug absent; pair absent; no origin record | correct |
| `setBeamLevel`, `beamAutoOff` | already own level; child fails | correct |
| `goalWorkOf` | zero `TaskView`; limit reached; done project | level correct; the reason for a done project is wrong (F5) |
| `recordGoalWork` | `""`→ended, going→ended, going→`""`, ended→going | correct |
| `recordGoalWork` | `""`→`""` and ended→`""` with auto on | wrong (F4) |
| `recordGoalWork` | `TurnAutoOff` fails; `UpdateState` fails | retried on the next tick, correct |
| `autoOffText`, `budgetNote` | prime; other project; own beam; empty `restart` | correct |
| `LookupPullRequest` | empty chain; merge task; marked beam at the head; marked beam above a task | correct |
| `TaskSettingChainFromBoard` | non-beam project with the field; absent beam | correct |
| `writeNewBeamSettings`, `selfDrivenGoalRuns` | slug absent; root-driven; limit reached; re-run after a failed commit | correct on its own; see F1 |
| `normalizeGoalFields`, `checkActionFields` | field on a task, note or action | correct |
| `checkGoalChanges`, `checkReplayedApproval`, replay field | orch or operator change; approval merged with a changed field | correct |
| `printGoal`, `DobbyTasks` | not approved; done | correct |

## Findings

**F1. MEDIUM, design. `internal/beamcli/startgoal.go:89` (comment and `Marked` read)**
- **Summary:** a beam run that passes Beam-Up during the verb can leave auto unset, while the verb says the run will turn it on.
- **Case:** a root-driven beam's run is in Beam-Up.
  1. `writeNewBeamSettings` reads `RootDriven` true and writes no `beam.autonomy`.
  2. `start-goal` writes the board and reads `Marked` false.
  3. `MarkBeam` then marks the pair.
- **Result:** the bring-up step reads the board later, so the dobby and orch start with auto inherited. The verb exits ok, saying the run "turns auto on". Nothing sets auto until someone runs the verb again.
- **Why:** the comment's claim holds only if the board read and the mark are one step, and they are not.
- **Evidence:** `internal/loomcli/pawlwiring.go:98-108`, `:303-309`, `:335`; `internal/beamcli/startgoal.go:89-97`.

**F2. MEDIUM, design. `internal/beamcli/startgoal.go:183-184` (`SetOff`)**
- **Summary:** the guard against an agent undoing an off passes when the level cannot be read.
- **Case:** the board or a `beam.yaml` read fails, or the beam's own file holds an invalid value. `ReadAutonomyState` returns `Read` false. The code discards the refusal and returns `false, nil`. An orch session then goes on to `TurnAutoOn`, which writes `on`.
- **Why:** the error branch at `startgoal.go:134-136` can never fire for a failed level read.
- **Fix:** return an error when `Reading.Read` is false.
- **Evidence:** `internal/hubgeom/autonomy.go` (`unread` in `readAutonomyState`); `internal/hubgeom/autonomyset.go:37-43`.

**F3. LOW, design. `internal/beamcli/startgoal.go:77-98`**
- **Summary:** the goal, the budget and the off guard are judged once, before `createSteps`, and not again before `TurnAutoOn`.
- **Case:** `createSteps` can push the board, with up to 20 tries. The hours limit falls in that window on a beam that is up. Its dobby turns auto off and records `ended`, and the verb then writes `on`. The dobby sees `ended == ended` and never acts again, so auto stays on past the limit.
- **Evidence:** `internal/dobbyengine/goalautonomy.go:62-64`; `internal/boardengine/ownerset.go`, `ownerPushAttempts`.

**F4. LOW, design. `internal/dobbyengine/goalautonomy.go:62-65`**
- **Summary:** an end of the work is missed when the dobby had not recorded `going` since auto came on.
- **Case a:** Beam-Up writes auto on, and the operator withdraws the approval before the new dobby's first start step. The record is `""` and the work is `""`, so nothing happens.
- **Case b:** the record is `ended`. The operator raises the limit, runs `start-goal`, and withdraws the approval before the next start step. `ended`→`""` does not turn auto off.
- **How long the window is:** normally one tick. It is longer while a catch-up is owed or passes are held, since `startReady` then returns before `settleGoalAutonomy`.
- **Evidence:** `internal/dobbyengine/starts.go:174-186`; `internal/loomcli/pawlwiring.go:307-309`.

**F5. LOW, design. `internal/dobbyengine/goalautonomy.go:26-27`**
- **Summary:** a project marked done is recorded with a false reason.
- **Case:** `GoalStands` is also false for a done project. Auto does go off, but the event record says "the approval of the goal no longer stands", although the approval still stands.
- **Evidence:** `internal/boardengine/goalbudget.go`, `GoalStands`.

**F6. LOW, design. `internal/beamcli/startgoal.go:93-96`**
- **Summary:** for a beam whose run halted before Beam-Up, the verb says the run turns auto on, but nothing resumes that run.
- **Case:** any state but done counts as `RunLive`, so no first pass starts, and `Marked` is false. The printed way forward leaves out the resume, so "run it again" changes nothing.
- **Evidence:** `internal/beamcli/create.go:243-244`; `internal/pawlengine/beamup.go`, whose halt names `lym loom resume`.

**F7. NIT, consistency. `internal/beamcli/startgoal.go:131-132`**
- **Summary:** a failed `Marked` read is returned bare, with no verb name or way forward. The same read at `startgoal.go:90-92` is wrapped with both.

**Outside my lens:** `internal/hubgeom/beammodes.go:187` reads `PullRequest` without `LookupPullRequest`, so the board files can show `off` for a beam that lands by review.

## Tool calls

1. Read the dobby's wake constants, `EpisodeSet`, and the guards in `land.go`. My context lacked the tick interval, how repeated failures are logged, and who may land a beam.

I created no throwaway repository.
