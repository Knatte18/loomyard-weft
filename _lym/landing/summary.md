# Fix Weaver stops that repeat on a step only the parent can take

Weaver could leave a run stopped, or stop it again, on a step only the run's parent can take.
This change fixes three such cases.

Closes #436
Closes #437
Closes #441

## What changes

- **Resume after `lym weaver reset`.**
  The reset's records commit now carries the `Run-Transition` trailer, so the run's last transition names the start commit.
  Before, the next resume waited for origin to receive a commit the reset had dropped.
- **Re-entry after a needs-parent stop.**
  The new attempt's prompt states the need, lists the drift amendments recorded since the stop,
  and tells the agent to let the batch gates judge the committed tree before it reports `NEEDS_PARENT` again.
- **Intended drift.**
  The batch prompt tells the agent to rewrite its report as `NEEDS_PARENT`, with a `need` naming `lym drift amend` and the cells.
  The drift gate's next failure under that report ends the attempt with no further re-prompt.
  Running the row again before the parent records an amendment is refused without starting an attempt.

## Design decisions

- The hand-over is recognised by the report's `need` containing the text `lym drift amend`.
  A `NEEDS_PARENT` report for another step keeps the drift gate's ordinary re-prompts and sets no refusal.
- The drift gate still runs first, so a drift that the code has cleared passes whatever the report says.
- A `pass_on_cap` drift entry is left as it was.
- The refusal lifts once any new drift amendment exists; it does not check that the amendment covers the named cells.
  The gate judges that on the next attempt.
- The refusal comes before the plan baseline is restamped.
- The Weaver state file gains optional fields for the stop's drift facts.
- The drift expectation itself is unchanged:
  a planner or worker still learns of a cell it does not cover only when the drift gate fails.

## To check

- `asksForDriftAmend` in `internal/weaverengine/strand.go` decides the hand-over, so that not every `NEEDS_PARENT` report triggers it.
  It is a substring match: a `need` that mentions `lym drift amend` only to rule it out also counts.
- `contracts/stencils/weaver/weaver-template-batch.md` asks for the report to be written exactly once,
  and now allows one rewrite for a drift finding.
  Check that the two instructions read as consistent.
- A parent that wants the code fixed instead of the drift accepted still meets the refusal until an amendment is recorded.
  Check that this is acceptable.
- The new tests in `internal/weaverengine` use a fake runner, and the diff adds no test of `weaverDriftAmendments` in `internal/loomcli`.
  An intended drift handed over by a live agent, amended and resumed, is worth running by hand.

## Merge danger

**Door:** two-way
**Blast radius:** weaver
