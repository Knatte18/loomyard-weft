# Make a project with an approved goal run by itself in one step

A new beam is root-driven, so it had no dobby or orch before `lym adopt <slug>` and `lym beam start <slug>`,
and auto set for that beam alone did nothing until then.
`lym beam start-goal <slug>` now makes a project whose goal the operator has approved ready to run by itself.

## What changes

- **`lym beam start-goal <slug>`** takes the steps of `lym beam create`, but the beam is self-driven from the start,
  so its own run brings up its dobby and orch.
  A root-driven beam is made self-driven, and one that is up already gets auto on and its dobby and orch from the verb itself.
  Each step whose result stands is skipped, so a second run finishes one that stopped halfway.
- **Refusals.** The verb refuses a goal the operator has not approved and a budget that has reached a limit.
  From an agent session it also refuses a beam whose own level has auto off.
- **Auto on.** A new self-driven beam under an approved goal gets `autonomy: on` in its own `beam.yaml`, whatever the hub has set.
  Every other new beam still starts with no level of its own.
- **Auto off.** The beam's dobby sets `autonomy: off` on the beam when a limit of the budget is reached or the approval is withdrawn.
  The budget notice and the operator's note then name `lym beam start-goal` as the way to turn it on again.
- **`end_pull_request`** is a new field on a project.
  With `true`, the beam's own landing reads `beam.pull_request` as `review`, so it waits for the operator's approval on GitHub.
  Without it, the beam's `beam.pull_request` decides, as before.
  Once the goal is approved, only the operator changes the field.

## Decisions to know

- The approval is what turns auto on. After auto was turned off, by the operator or at a limit,
  only the operator's shell turns it on again, so no agent can undo that off by running the verb once more.
- The dobby acts once per end of the work. A level the operator sets by hand afterwards stands.
- `end_pull_request` is a board field and not a value in the beam's `beam.yaml`, since the beam's tasks fork that file
  and would then each wait for a review. It is the one value a beam's landing reads from its board entry,
  and `pattern/PATTERN-config-layers.md` says so.
- The verb flags nothing ready. A beam still lands only through `lym beam ready` or `lym beam land` on the operator's word.
- The owner write has a new `SelfDriven` request beside `Takeover`:
  it makes a root-driven beam self-driven and never takes a beam another machine owns.

## Not covered

Nothing on the board records that a goal is reached, so auto does not go off for that yet.
`goalWorkOf` in `internal/dobbyengine/goalautonomy.go` is the one place that decides when the work has ended, and where that case belongs.

## To check by hand

No test was run on this change; the packages it touches pass `go vet`.

- `TestStartGoal` in `internal/beamcli` is a new test, since none covered the verb; it runs the steps over fakes.
- No test brings up a real dobby and orch through the verb.
  To see that, run `lym beam start-goal <slug>` on a project with an approved goal,
  and read `lym beam status` and `lym beam autonomy` in the beam's worktree once its Beam-Up row is done.
- An older binary keeps `end_pull_request` on the board but does not act on it:
  a beam landed by one follows its `beam.pull_request`.

## Merge danger

**Door:** one-way
**Blast radius:** beams
