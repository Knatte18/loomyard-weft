---
round: 2
focus:
  - "Who can turn auto on: in the SetOff closure of hubStartGoalDeps and in refuseAgentOverSetOff (internal/beamcli/startgoal.go), can an agent session reach the write of auto on when the level does not read, when the operator stepped the bar from on to inherit, or after a rerun or an earlier stop of the work?"
  - "Beam-Up and start-goal together: with the MarkBeam closure of pawlDeps (internal/loomcli/pawlwiring.go) and the unmarked branch of startGoal (internal/beamcli/startgoal.go), does every order of the board write, the mark and the board read end with auto as the verb reports, for a running, a halted and a newly started run?"
  - "Auto off when the work ends: with goalWorkOf and settleGoalAutonomy (internal/dobbyengine/goalautonomy.go) and every place that turns auto on, does a reached limit, a withdrawn approval or a done project turn auto off once with a true reason, and what does the diff do when the goal is reached?"
  - "Tests against real modules: in internal/beamcli/startgoal_test.go and internal/loomcli/recordsfamily_beam_test.go, is every record of another module written by that module's writer, does each fake stand only where PATTERN-test-stand-ins allows one, and does each test fail when the behaviour it names is broken?"
  - "Text against behaviour: do contracts/orchrole/orch-role.md, contracts/orchrole/role-beams.md, the set-autonomy action in internal/stopclass/actions.go, docs/overview.md, the package docs of internal/beamcli and internal/dobbyengine, and the pull request cell built by readBeamSettings (internal/hubgeom/beammodes.go) each state what the code now does for a beam under an approved goal or marked for an end pull request?"
---
