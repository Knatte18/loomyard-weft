---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/loomcli/recordsfamily_beam_test.go:101
    summary: "The new subtest writes boardengine's board.json by hand, goal_approved included, which PATTERN-test-stand-ins forbids: a record of another module is written by that module's own writer."
    fix: "In MarkBeamTurnsAutoOnUnderAnApprovedGoal, replace the writeConfigFile call with boardengine's own writers over h.BoardDir(): load the config with boardengine.LoadConfig(configengine.Dirs{Board: h.BoardDir()}, \"board\"), set cfg.Path to h.BoardDir(), and with boardengine.New(cfg) upsert the project recordsGoalPair with a body that states a goal and checks in the form ParseGoal reads and with a budget; then call ApproveGoal on it, and boardengine.SetOwners with Beam and SelfDriven true. cli_integration_test.go in internal/beamcli builds its board with New, UpsertTask and SetOwners in this way, and ApproveGoal is exported and takes a board with an empty StrandName. Keep both assertions. Unverified: whether loomcli's board fixtures need a replay or skip setting for SetOwners, and that the subtest still fails once writeNewBeamSettings stops writing autonomy on."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/beamcli/startgoal_test.go:79
    summary: "TestStartGoal hand-fakes the answers of boardengine, fabricengine and hubgeom through the seams Project, Marked and SetOff, which PATTERN-test-stand-ins forbids, and so no test runs the real SetOff, which is wrong (F3, F4)."
    fix: "Take the reads from the real modules: move the rows onto a hubforge hub (the package's BeamHub registration is used by cli_integration_test.go at tier 1), make the project with boardengine's UpsertTask, ApproveGoal and SetOwners, mark the pair with fabricengine.MarkBeam, set the beam's own level with configengine.Set, and use the Project, Marked and SetOff closures hubStartGoalDeps returns. Replace only the seams that start a process or an agent, StartRun, ResolveAccount, TurnAutoOn and BringUp, with ones that record the call, and name in the test why. Keep the rows for the refusals, the rerun and the session over a beam with auto off. Unverified: whether TurnAutoOn can run for real in a test binary, since it starts a lym child, and whether the package's time budget holds the extra tier 1 work."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/startgoal.go:183
    summary: "SetOff discards the refusal of ReadAutonomyState and answers false when the level does not read, so an agent session passes the guard and start-goal writes auto on over a level nobody could read."
    fix: "In the SetOff closure of hubStartGoalDeps, keep the refusal ReadAutonomyState returns, and when state.Reading.Read is false return an error: the refusal when it is non-nil, else one saying the autonomy level of the beam does not read and naming the lym log for the cause, as readBackAutonomy does. refuseAgentOverSetOff already wraps that error with the verb and a way forward."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/beamcli/startgoal.go:184
    summary: "An agent can turn auto on again after the operator turned it off with one click: the bar steps from on to inherit, an inherited off is not counted as set off, and start-goal then writes on."
    fix: "Make SetOff answer true also when the level in force does not run the module and the work under this goal has been recorded before: read dobbyengine.ReadState at the StatePath of hubgeom.DobbyGeometry(prime, slug), and treat a non-empty GoalWork as recorded. A beam that was up before the approval has an empty GoalWork, so an orch's first start-goal on it still passes, and so does a rerun after a stop before auto came on. Update the texts that say \"a beam whose own level has auto off\": the doc comments of SetOff and refuseAgentOverSetOff, the verb's Long, internal/beamcli/doc.go and contracts/orchrole/role-beams.md. Add the case as a row of TestStartGoal. When F5's fix lands too, a beam brought up without auto no longer records going, which this rule relies on."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/pawlwiring.go:98
    summary: "start-goal run while a root-driven beam's run is at Beam-Up can leave auto off for good: the run read the board as root-driven before the verb's write and marks the pair after the verb read it as unmarked, yet the verb reports that the run turns auto on."
    fix: "In the MarkBeam closure of pawlDeps, use the bool fabricengine.MarkBeam returns: when it newly marked the pair, call selfDrivenGoalRuns(hub, slug) again, and when that is true and the beam's own files set no beam.autonomy (dobbyengine.OwnSettingFile returns an empty path), write beam.autonomy on and commit beam.yaml as writeNewBeamSettings does; move that write and commit into one function both use. start-goal writes the board before it reads the mark, so a mark that comes after the verb's read is followed by a board read that sees the self-driven beam. Then the comment at internal/beamcli/startgoal.go:89 holds; reword it to say the run reads the board again once it has marked the pair."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/goalautonomy.go:24
    summary: "The goal asks for auto to go off when the goal is reached, and nothing does it: goalWorkOf knows a reached limit and an approval that no longer stands, so a beam whose checks are all met keeps auto on until a limit or the project's end."
    fix: "No record says a goal is reached, and the board entry goal-evaluation owns the rule that settles it, so goalWorkOf has nothing to read. Leave the code in place and defer the finding to the run's parent, with the two choices: accept the gap here and have goal-evaluation turn auto off through goalWorkOf when it records a reached goal, or have this task build a recorded signal for a reached goal and read it in goalWorkOf."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/hubgeom/beammodes.go:187
    summary: "The board files show beam.pull_request off for a beam with end_pull_request, since readBeamSettings reads the key through LookupWithSource and only LookupPullRequest knows the mark, while BeamModes promises each setting as the runs read it."
    fix: "In readBeamSettings, when chain.Places[0].EndPullRequest is set, give PullRequest the value dobbyengine.LookupPullRequest(chain) returns, with SetBy the name of that first place, and read it through readBeamSetting otherwise. The chain readBeamSettings is handed comes from TaskSettingChain, which fills the mark for a beam. Say in the doc comment of readBeamSettings that a marked beam shows how its own landing goes. Add end_pull_request to an existing beam of internal/hubgeom/beammodes_integration_test.go for the case. Unverified: the wording the renderer in internal/boardengine/beammodes.go gives the cell, which must not say that the beam's beam.yaml set it."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:90
    summary: "The orch's always-loaded role says never set beam.autonomy yourself and the set-autonomy row gives it to the operator at both levels, while the new role-beams.md text tells the orch to run lym beam start-goal, which sets it."
    fix: "Add the one exception to both texts: in contracts/orchrole/orch-role.md:90, that `lym beam start-goal` under a goal the operator approved turns auto on for that beam, and the approval is the operator's word for it; and the same in the text of ActionSetAutonomy in internal/stopclass/actions.go:234. Then render the autonomy table in docs/overview.md from stopclass.RenderActions again, since TestOverviewAutonomyTable_MatchesTheRenderer compares the two."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2946
    summary: "The Autonomy section still says only the operator sets the level by hand, that lym never changes it on its own and that a new beam starts with none, and the Beam-Up text near line 1246 says the beam inherits its level; the diff ends all of these for a beam under an approved goal."
    fix: "In the Autonomy section, add that a self-driven beam under an approved goal is the exception: `lym beam start-goal` or its Beam-Up turns auto on, and its dobby turns auto off when a limit is reached or the approval is withdrawn. Correct \"lym never changes it on its own\" and \"a new beam starts that way\" to match. In the beam bullet near line 1246, say that Beam-Up sets beam.autonomy on instead for a self-driven beam under an approved goal."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/startgoal.go:98
    summary: "Auto can stay on after an end, because the dobby's record of the work is not reset when auto comes on: with the record at ended, a limit reached during the verb's own steps or again before the next start step changes nothing, and with an empty record a withdrawal before the first start step does not either."
    fix: "Once auto is written on, set GoalWork to going in the dobby's state record with dobbyengine.UpdateState at the StatePath of hubgeom.DobbyGeometry: in startGoal after TurnAutoOn, as part of that seam, and in internal/loomcli/pawlwiring.go after the beam.yaml with autonomy on is committed. The next start step then compares the board with going and turns auto off at either end. Export the going value from internal/dobbyengine for it. Unverified: that UpdateState makes the state file's directory in a beam whose dobby has never run, and that a record made before the dobby's first start changes nothing but the full pass a record with no pid already owes."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/startgoal.go:94
    summary: "For a beam whose run halted before Beam-Up, start-goal starts nothing, since every state but done counts as live, and still says the run turns auto on and starts the dobby and orch; a rerun changes nothing."
    fix: "In the unmarked branch of startGoal, when result.RunLive is set, read the state with deps.Create.RunStatus(slug), and when it is not shedengine.StateRunning set WayForward to say that the run stands in that state and brings nothing up until it goes on: run `lym batten status <slug>`, follow the way forward it gives for the halt, and the run's Beam-Up then turns auto on and starts the dobby and orch. Keep today's text for a running run and a newly started one. Add the halted case as a row of TestStartGoal."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/goalautonomy.go:27
    summary: "A project marked done also reads as GoalStands false, so auto goes off with the recorded reason that the approval no longer stands, which is untrue."
    fix: "Give the reason in goalWorkOf from what the TaskView holds: when boardengine.IsDoneStatus(project.Status) is true return the empty work with the reason that the project is done, and keep the withdrawn reason otherwise. TaskView.Status is what fastLanes in starts.go already judges the same way. Name the done project in the doc comment of settleGoalAutonomy too."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:444
    summary: "The package doc of the per-task lookup says the first place that sets the key decides, with no word of the EndPullRequest mark that now wins, and the doc does not mention the step that turns auto off."
    fix: "In the lookup text, add that a beam at the head marked for an end pull request lands by review whatever its files set, and that its tasks read their own places. Add one bullet where the package doc describes the reached budget or the start step: the dobby of a beam under an approved goal turns auto off for that beam once per end of the work."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/beamcli/startgoal.go:132
    summary: "refuseAgentOverSetOff returns a failed Marked read bare, while the same read in startGoal is wrapped with the verb and a way forward."
    fix: "Split the condition in refuseAgentOverSetOff: on an error return it wrapped as startGoal wraps its own Marked read, with the verb, the slug, %w and the rerun clause; on an unmarked pair return nil."
  - id: F15
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/ownerset.go:102
    summary: "The doc of OwnerRequest.RootDriven says a root-driven beam keeps no owner without Takeover, which SelfDriven now also changes."
    fix: "Change the two sentences to say that without Takeover or SelfDriven a root-driven beam the request names keeps no owner, and that with either the write records the owner and makes the beam self-driven."
---

# Code review, round 1

I reviewed `git diff aa98c5d66b49440272cf3ecc31ff3d125cfc8e59..HEAD` against the task's Goal.
The verb, the approval check, the limit end and the pull request field are built as asked.
The verdict is BLOCKING because two tests break `PATTERN-test-stand-ins`.
The most important code faults are F3 and F4, two ways an agent can get auto on where the operator's approval does not cover it.

The tier0 tests of `beamcli`, `dobbyengine`, `boardengine`, `hubgeom` and `loomcli` pass on this tree: 5022 passed, 60 skipped.
The findings on races and restarts come from reading the code; I did not drive them.

## Verdict per focus entry

1. **Auto off when the work ends.**
   A reached limit turns auto off, also when the write fails first.
   A goal whose checks are all met does not (F6).
   A project marked done does when the beam's dobby still runs, with a false reason (F12).
   I did not trace whether a beam's dobby still runs after its landing.
2. **The GoalWork transitions.**
   A first tick at a reached limit turns auto off, and a raised and later reached limit does so again.
   A level a hand set stands while the state is unchanged.
   Narrow windows leave auto on (F10).
3. **Who can turn auto on.**
   Adopt and create reach auto on only for a self-driven beam under a standing approval, so the approval covers both.
   The guard for a session fails on an unreadable level (F3) and on an inherited off (F4).
4. **Run again after a stop.**
   A stop after the board write, the run start or the auto write is finished by a rerun.
   The concurrent beam run is F5, and a halted run F11.
   A done run whose pair stands is refused by the first pass, as for create.
5. **`end_pull_request` at the landing.**
   Both landing readers, `internal/beamcli/deps.go` and `internal/loomcli/landingdeps.go`, go through `LookupPullRequest`.
   Only the board's display does not (F7).
   With the field, a flagged beam waits for the operator's review.
   Without it, it lands once flagged, and the role text leaves the flag to the operator's word, as before.
6. **The self-driven owner write.**
   `lym beam create` behaves as before over each prior entry state.
   start-goal refuses a beam another machine owns, or one whose parent another machine owns, and names the adopt.

### [BLOCKING] A test writes the board's record by hand

**Location:** `internal/loomcli/recordsfamily_beam_test.go:101`
**Issue:** The new subtest writes `board.json` as a string literal.
`PATTERN-test-stand-ins` says "A record of another module is written by that module's own writer" and "No change adds a stand-in this rule forbids."
Other tests in the package do the same, but the rule only lets the fakes written before it remain.

### [BLOCKING] TestStartGoal fakes the modules it depends on

**Location:** `internal/beamcli/startgoal_test.go:79`
**Issue:** The rows script what `boardengine`, `fabricengine` and `hubgeom` answer.
The rule says "when another module fills the seam in production, the fake simulates that module."
The cost is visible here: `SetOff` is a constant in the test, so the faults in the real one pass.

### [MEDIUM] The session guard passes when the level does not read

**Location:** `internal/beamcli/startgoal.go:183`
**Issue:** `ReadAutonomyState` answers `Read` false on a failed board read or an invalid value.
The closure then returns `false, nil`, so an orch session goes on and `SetAutonomy` writes `on`.

### [MEDIUM] An off the operator set by inherit is not guarded

**Location:** `internal/beamcli/startgoal.go:184`
**Issue:** The bar's toggle goes off, on, inherit.
From on, the operator's next click gives inherit, which reads off in a hub with auto off.
`SetOff` excludes an inherited level, so the orch can run the verb and turn auto on again.

### [MEDIUM] A beam run at Beam-Up can miss the self-driven write

**Location:** `internal/loomcli/pawlwiring.go:98`
**Issue:** The run reads the board, writes `beam.yaml`, commits it and only then marks the pair.
When start-goal's board write and mark read both fall inside that span, neither side turns auto on.
The bring-up step reads the board later, so the dobby and orch start without auto.

### [MEDIUM] Auto does not go off when the goal is reached

**Location:** `internal/dobbyengine/goalautonomy.go:24`
**Issue:** The Goal says "Auto goes off for the beam when the goal is reached or a limit ends the work."
The change description names the gap itself, and no entry of the record drops that half.
What settles a reached goal belongs to the sibling entry `goal-evaluation`, so the choice is the parent's.

### [MEDIUM] The board shows the wrong pull request setting

**Location:** `internal/hubgeom/beammodes.go:187`
**Issue:** A new goal beam holds `pull_request: off` in its own `beam.yaml`.
With `end_pull_request` its landing reads `review`, and the board files still show `off`.

### [MEDIUM] Two orch rules contradict each other

**Location:** `contracts/orchrole/orch-role.md:90`
**Issue:** The role line and the `set-autonomy` row leave every change of the level to the operator, with no exception.
The new text in `role-beams.md` has the orch run a verb that changes it.

### [MEDIUM] The overview still states the ended rules

**Location:** `docs/overview.md:2946`
**Issue:** The diff edits three other parts of the file and leaves the Autonomy section and the Beam-Up text as they were.

### [LOW] An end is missed when the record does not say going

**Location:** `internal/beamcli/startgoal.go:98`
**Issue:** `recordGoalWork` acts only on a change from its own last record.
Nothing resets that record when auto comes on, so an end that falls before the next start step is lost.
The window is usually one tick, and longer while a catch-up is owed or passes are held.

### [LOW] A halted run is reported as one that goes on

**Location:** `internal/beamcli/startgoal.go:94`
**Issue:** `createSteps` treats every state but done as a live run and starts nothing.
For a run halted before Beam-Up, the printed way forward promises steps that wait for a resume.

### [LOW] A done project gets a false reason

**Location:** `internal/dobbyengine/goalautonomy.go:27`
**Issue:** `Task.GoalStands` is false for a done project as well as for one with no approval, and the reason names only the second.

### [LOW] The dobby's package doc is stale

**Location:** `internal/dobbyengine/doc.go:444`
**Issue:** `pattern/PATTERN-config-layers.md` points to this doc for what each place of the lookup reads.

### [NIT] A bare error from the mark read

**Location:** `internal/beamcli/startgoal.go:132`
**Issue:** The caller sees neither the verb nor a way forward.

### [NIT] A field's doc is no longer true

**Location:** `internal/boardengine/ownerset.go:102`
**Issue:** `planOwnerWrite` now records an owner on a root-driven beam under `SelfDriven` too.

## Rejected

- The shortened `lane` help line in `internal/boardcli/cli.go` as unrequested scope: it makes room for the new field in a help text whose length a test caps.
- `lym beam ready` checks no caller: that is unchanged by the diff, and the role text leaves the step to the operator's word.
- Auto off on a withdrawn approval as unrequested scope: it follows from the bound that the approval is what turns auto on.
- A goal beam made root-driven keeps its own auto level with no dobby to turn it off: root-drive is a separate verb, and the budget still stops new starts.
