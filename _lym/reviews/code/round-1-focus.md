---
round: 1
focus:
  - "Auto going off when the work ends (internal/dobbyengine/goalautonomy.go): the goal names two ends, 'the goal is reached' and 'a limit ends the work'. Trace what board state each takes, including a goal whose checks are all accepted while the project is not yet done, and a project marked done. Settle whether each end turns auto off, and whether a dobby is running to act on it."
  - "The GoalWork transitions in internal/dobbyengine/goalautonomy.go: walk the first tick with no earlier record, a dobby that was down or restarted across a change, a limit raised and reached again, and a run of start-goal between two ticks. Settle whether auto can stay on after an end, or go off over a level a hand set."
  - "Who can turn auto on: the goal says no agent may do it for a beam in another way than today. Trace every path that reaches beam.autonomy on, namely refuseAgentOverSetOff and TurnAutoOn in internal/beamcli/startgoal.go and writeNewBeamSettings in internal/loomcli/pawlwiring.go, also when reached through `lym beam start`, `lym adopt` or a pair not yet marked as a beam. Settle whether an agent can get auto on where the operator's approval does not cover it, or after it was turned off."
  - "Run again after a stop halfway: check `lym beam start-goal` against a stop after each step, against a concurrent beam run that marks the pair between the board write and the Marked read, and against an existing root-driven beam with a run that is live, halted or done. Settle whether each ends with a self-driven beam, auto on, and a dobby and orch up, and whether the way forward printed is true."
  - "end_pull_request reaching the landing: LookupPullRequest reads TaskSettingPlace.EndPullRequest. Follow where that field is filled (internal/hubgeom/tasksetting.go) and every reader that decides how a beam's own landing goes. Settle whether any of them still reads the beam's files, and whether the beam lands only on the operator's approval both with the field and without it, under auto on."
  - "The self-driven owner write (internal/boardengine/ownerplan.go, ownerset.go, internal/beamcli/create.go): settle whether `lym beam create` behaves as before over every prior entry state, and what start-goal does to a beam that another machine owns or that inherits its owner."
---

Seed pass: no plan is present, and the decision record holds only the Goal section.
The entries therefore measure the diff against the five bounds and three results the Goal names.
