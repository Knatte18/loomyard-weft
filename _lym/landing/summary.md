# Stop Weaver from stopping again on a step the parent already took

Three Weaver faults left a run stopped, or stopping again, on a step only the run's parent can take.

## A reset records the run's transition

`lym weaver reset` moves the task branch back to the run's start commit, then commits its plan restore and archived run record.
That commit carried no `Run-Transition` trailer.
A resume checks origin for the code tip the run's last transition names, and that transition still named a commit the reset had dropped.
The dropped commit is on no branch, so the resume waited for a push that never lands.

The reset's `Commit` seam in `internal/weavercli/wiring.go` now commits through `CommitAnchoredPathsWithTrailers` with the run's transition trailer,
as `lym webster reset` already does.
The commit's `Warp-SHA` is the start commit, so the resume after a reset passes the code-tip check.

## An intended drift goes to the parent at once

A batch attempt whose drift gate found a changed cell was re-prompted to restore the value until the gate's budget ran out.
When the change is the batch's purpose, the attempt can only undo its own cards, and only the parent's `lym drift amend` accepts the drift.

- `batchGateSpec` wraps the row's drift entry, named by the new `RunDeps.DriftGate`.
  The entry still runs first.
  When it fails and the attempt's report is `NEEDS_PARENT`, the failure becomes terminal, so no further re-prompt is sent and the needs-parent verdict stops the row.
- The attempt records whether its drift entry was the one still failing (`AttemptState.DriftGateFailed`).
  Its needs-parent stop then records that it awaits a drift amendment and how many amendments stood at the stop
  (`StopRecord.AwaitsDriftAmend`, `StopRecord.DriftAmendments`).
- A re-entry of such a stop refuses at once, starting no attempt, until the parent has recorded another amendment.
  Its way forward is `lym drift amend`, then the re-entry step.
- The batch prompt tells the attempt to report `NEEDS_PARENT`, naming `lym drift amend` and each cell, when a drift finding is its cards' intended result.

## The re-entered attempt is told what the parent did

After a needs-parent stop, the next attempt's "Why this attempt exists" section rendered `none`:
the failure digest covered failed, lost and fault attempts alone.
The attempt did not learn that the parent had settled the stop, so it repeated it.

The digest now names the need the earlier attempt stopped on, says the parent has since settled the stop,
and lists the drift amendments recorded since the stop.
It ends by telling the attempt to let the batch's gates judge the committed tree before it reports `NEEDS_PARENT` again.
`RunDeps.DriftAmendments` reads the amendments; `internal/loomcli` wires it to the drift scope record,
rendering each amendment's kind, author and time, and its entries or accepted paths.

## Design decisions

- The terminal hand-off applies to the drift entry alone.
  A `NEEDS_PARENT` report over a failing card test keeps its re-prompts, since code can still clear that failure.
  The verdict is unchanged either way: a `NEEDS_PARENT` report already ended the attempt as needs-parent.
- Whether the attempt then lets the gates run before it asks again is left to the prompt.
  Go does not reinterpret a `NEEDS_PARENT` report whose gates passed, since the report may name a step other than the earlier one.
- A failed read of the amendments at stop time is appended to the stop's cause instead of failing the stop, so the stop record is still saved.
- The weaver wiring in `internal/loomcli/wiring.go` folds one three-line closure onto one line, so that file still shrinks, and its file-length entry drops by one.

## Tests

- `TestResetDepsFor_SeamsResetATaskPairThroughTheHub` now checks that the reset's records commit carries the run's `Run-Transition` trailer and the start commit as `Warp-SHA`.
- `TestRun_Reentry` gains two cases.
  One stops on a `NEEDS_PARENT` report over a failing drift entry, then checks that the re-step refuses with no new attempt.
  It then records an amendment and checks that the re-entered attempt's prompt names the need, the amendment and the gate rule.
  The other checks that the drift entry fails with a re-prompt under an OK report, and fails terminally under a `NEEDS_PARENT` report, naming the need and the drift.

## Merge danger

**Door:** two-way
**Blast radius:** weaver
