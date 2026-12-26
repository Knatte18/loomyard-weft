# beam: add start-goal to run a project with an approved goal by itself

`lym beam start-goal <slug>` makes a project whose goal the operator has approved a self-driven beam,
with its own dobby and orch and with auto on for that beam alone, whatever the rest of the hub has set.
Without it, a new beam gets no dobby or orch until `lym adopt` and `lym beam start`,
so auto set for that beam alone does nothing until then.

The verb takes the steps of `lym beam create` and can be run again after a stop halfway.
It refuses what `create` refuses, and also a goal that is not approved and a budget at its limit.
A new beam's Beam-Up turns auto on and starts the dobby and orch; for a beam that is up already, the verb does both.

A project also gets an `end_pull_request` field.
With it, the beam's own landing reads `beam.pull_request` as `review`; the beam's tasks never read it.
After the approval only the operator changes it.
With the field or without, the beam lands only on the operator's word, and the verb flags nothing ready.

The beam's dobby turns auto off once when a limit of the budget is reached,
the approval is withdrawn or the project is done.

## Design decisions

- The approval is the operator's yes to auto.
  lym turns it on only through `start-goal` and through Beam-Up of a self-driven beam under an approved goal.
  The orch rules name `start-goal` as their one exception to the operator setting the level.
- Reaching the goal does not turn auto off, because nothing records that a goal is reached.
  Auto stays on until a budget limit, a withdrawn approval or the project being done.

## To check

- From a lym session, `start-goal` refuses a beam that is up and has auto off by its own level,
  or reads an inherited off while the dobby's record holds work under the goal.
  Check that an off the operator set, also by going back to inherit, cannot be undone this way
  (`SetOff` in `internal/beamcli/startgoal.go`).
- The same rule stops an orch's first `start-goal` on a self-driven beam that is up,
  once its dobby has read the approval, though nobody turned auto off.
  Decide whether erring toward refusal is right.
- Check that the same verb refuses an agent session when the autonomy level does not read.
- No end-to-end run of the verb was made:
  `TestStartGoal` records the run start, account lookup, auto write and bring-up instead of performing them.
- No test reaches these paths:
  the auto write in `turnOnMissedAuto` for a board write that came after the start settings (`internal/loomcli/pawlwiring.go`),
  the halted-run message in `unmarkedNextStep` and the real auto-off write in `beamAutoOff`
  (both under `internal/beamcli/startgoal.go`),
  and in `internal/boardengine/goalapproval.go` the refusal of `end_pull_request` on an entry that is no project
  and a replayed approval that differs only in that field.
- Check that `start-goal` run while Beam-Up is in progress does not leave auto off (`internal/loomcli/pawlwiring.go`).
- Check that the new subtest in `internal/loomcli/recordsfamily_beam_test.go` and `TestStartGoal`
  in `internal/beamcli/startgoal_test.go` use other modules' real writers and reads, with no stand-in for them.
- Check that the board files show `review` for a beam with `end_pull_request` (`internal/hubgeom/beammodes.go`).
- Check that the autonomy rules in `contracts/orchrole/orch-role.md`, `internal/stopclass/actions.go`
  and `docs/overview.md` match the new behavior.

## Merge danger

**Door:** one-way
**Blast radius:** beam
