# Under autonomy a raddle proposal waits for its parent's approval

Under `beam.autonomy` halts or full, a raddle run filed its split as soon as the proposal passed its checks, because autonomy forced `loom.raddle.auto_approve` on.
Nothing reviewed the split.
Until raddle's splits can be trusted, a run under autonomy now puts its proposal to its parent and files it only once the parent approves it.
With autonomy off the behaviour is as before: `loom.raddle.auto_approve` chooses between auto mode and the operator's approval in the pane.

## What changes

- **A third raddle mode, `parent`.**
  `loomengine.RaddleModeAt` picks the mode a run records at its first Raddle-Write call.
  At halts and full the mode is `parent` and the auto-approve key is not read.
  At off the key gives `auto` or `interactive`.
  `RaddleMode.AwaitsApproval` covers `interactive` and `parent`, the two modes that file only on a recorded approval.
  So a parent-mode run clears its approval on a return, its seat ends on the approval record, and Raddle-File refuses a proposal with no matching approval.
- **The Raddle-Write seam.**
  `RaddleWriteDeps.AutoApprove` is replaced by `Mode`, which the loom wiring builds from the run's autonomy level and the setting lookup.
- **The agent's instructions.**
  In parent mode the seat is not interactive.
  The agent runs `lym loom raddle-propose` and puts the proposal to its parent with `lym creel post --parent --expect-reply`.
  It revises on a requested change and runs `lym loom raddle-approve` only on the parent's explicit approval.
- **The verbs.**
  In parent mode the waiting notice, `raddle-propose`'s note and `raddle-approve`'s ways forward name the parent instead of the operator.
- **The settlement table.**
  The raddle row now reads "approve a raddle proposal at Raddle-Write, which files it", with `orch` at halts and full instead of `lym`.
  `ApplyAutonomy` turns `Raddle.AutoApprove` off wherever that row does not read the setting, and the setting lookup no longer forces the loom key.
- **The orch's role.**
  The waiting line names whose approval the split waits for.
  For the operator's, the orch relays a split-ready notice as before.
  For its own, it reads the proposal against the Sketch's decision record and the board, and answers the agent's ask with approve or the change it wants.
  It never edits or files the split itself, and it handles an ask forwarded as an `[autonomy] question` the same way.
- **The answerer.**
  Its instructions have it hand every ask about a raddle proposal's approval or changes on to the orch.
- **Texts.**
  Help, docs, specs and the `halts` level's descriptions no longer say a raddle split's approval is always the operator's.

## Design decisions

- Under autonomy the parent's approval replaces `loom.raddle.auto_approve`, even when a profile sets the key true.
  Honouring the key there would let a proposal approve itself again.
- The waiting notice is still posted in parent mode, worded for the parent.
  `raddle-approve` refuses until it is posted, so the run's state keeps recording that the approver was told.
  The agent's own creel ask carries the split and gets the reply.
- The dobby's declared wait stays limited to interactive mode.
  A parent-mode agent waits on a creel ask that expects a reply, as any agent waits on its parent.
- The mode is recorded once per run, so a run that already recorded `auto` keeps filing without approval.

## To check by hand

- **A cold answerer could approve a raddle split** (`contracts/stencils/autonomy/autonomy-answerer.md`).
  At full the agent's ask can reach the answerer before the orch.
  The new hand-on bullet there, and the forward handling in `contracts/orchrole/orch-role.md`, are instructions only: no code stops an answerer from answering "approve".
- **The merge is a one-way door** (the raddle state record's `mode`, `internal/loomshed`).
  A binary from before this change reads `parent` as auto mode and would file an unapproved proposal.
  Before reverting, check that no raddle run recorded in parent mode is still in flight.
- **A missing space** in `internal/loomcli/arbiterprompt.go`.
  The raddle recipe's description now joins "lands no code." to the repair-verbs sentence with no space between them.
- No live raddle run under autonomy, with an agent asking and its parent answering, is covered by the tests.

## Tests

- `TestRaddleModeAt` pins the mode at each level, that halts and full never read the key, and that a setting error passes through.
- `TestRaddleTable`, `TestRaddleWrite`, `TestRaddleFile`, `TestRaddleWriteEnvStoreCold` and `TestRaddleProposeVerb` gain parent-mode cases.
- The autonomy integration test checks the wired raddle mode on a real hub: `parent` at halts and full, `interactive` at off.
- The settlement-table, `ApplyAutonomy` and setting-lookup tests follow the changed raddle row.

## Merge danger

**Door:** one-way
**Blast radius:** raddle
