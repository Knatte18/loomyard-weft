# Under autonomy a raddle proposal waits for its parent's approval

Under `beam.autonomy` halts or full, a raddle run used to file its split as soon as the proposal passed its checks, because autonomy forced `loom.raddle.auto_approve` on.
Nothing reviewed the split.
Until raddle's splits can be trusted, a run under autonomy now puts its proposal to its parent and files it only once the parent approves it.
With autonomy off, nothing changes: `loom.raddle.auto_approve` still chooses between auto mode and the operator's approval in the pane.

## What changes

- **A third raddle mode, `parent`.**
  `loomengine.RaddleModeAt` picks the mode a run records at its first Raddle-Write call.
  Where the settlement table gives the raddle approval to the orch, at halts and full, the mode is `parent` and the auto-approve key is not read.
  At the level off the key gives `auto` or `interactive`, as before.
  `RaddleMode.AwaitsApproval` covers `interactive` and `parent`, the two modes that file only on a recorded approval.
  Raddle-Write, Raddle-File and the cold-proposal store now ask it instead of testing for interactive mode.
  So a parent-mode run clears its approval on a return, its seat ends on the approval record, and Raddle-File refuses a proposal with no matching approval.
- **The Raddle-Write seam.**
  `RaddleWriteDeps.AutoApprove` is replaced by `Mode`, which reports the mode itself.
  The loom wiring builds it from the run's autonomy level and the setting lookup.
- **The agent's instructions.**
  In parent mode the seat is not interactive.
  Its mode text has the agent run `lym loom raddle-propose` and put the proposal to its parent with `lym creel post --parent --expect-reply`.
  It presents the proposal as in interactive mode.
  It revises the proposal on a requested change and runs `lym loom raddle-approve` only on the parent's explicit approval.
  The return note sends a returned proposal back to the parent.
- **The verbs.**
  In parent mode, `raddle-propose`'s waiting notice reads `... passes its checks and waits for your approval, ...`, and its note and `raddle-approve`'s ways forward name the parent instead of the operator.
- **The settlement table.**
  The raddle row now reads "approve a raddle proposal at Raddle-Write, which files it", with `orch` at halts and full instead of `lym`.
  `ApplyAutonomy` turns `Raddle.AutoApprove` off wherever that row does not read the setting.
  The setting lookup no longer forces the loom key.
  The overview's copy of the table, the `raddle-approve` and `loom.raddle.auto_approve` entries in the overview, and the key's template comment say the same.
- **The orch's role.**
  The orch reads which approval the waiting line names.
  For the operator's, it relays a split-ready notice as before.
  For its own, it reads the proposal against the Sketch's decision record and the board, and answers the agent's ask with approve or the change it wants.
  It never edits or files the split itself.

## Design decisions

- Under autonomy the parent's approval replaces `loom.raddle.auto_approve` entirely, even when a profile sets the key true.
  The task asks that a raddle proposal stop approving itself under autonomy.
  Honouring the key there would keep the hole the change closes.
- The waiting notice is still posted in parent mode, worded for the parent.
  `raddle-approve` still refuses until it is posted, so the run's state keeps recording that the approver was told.
  The agent's own creel ask carries the split and gets the reply.
- The dobby's declared wait stays limited to interactive mode.
  A parent-mode agent waits on a creel ask that expects a reply, the same way any agent waits on its parent, not on the operator's pane.

## Tests

- `TestRaddleModeAt` pins the mode at each level, that halts and full never read the key, and that a setting error passes through.
- `TestRaddleTable` gains parent-mode rows: a non-interactive seat whose output is the approval record, with the creel ask in its prompt.
- `TestRaddleWrite` covers the parent mode: it is recorded once, and a return clears the approval and keeps the proposal.
- `TestRaddleFile`, `TestRaddleWriteEnvStoreCold` and `TestRaddleProposeVerb` gain rows for the approval check, the cold-store skip and the notice and note wording.
- The autonomy integration test now checks the wired raddle mode on a real hub: `parent` at halts and full, `interactive` at off.
- The settlement-table, `ApplyAutonomy` and setting-lookup tests follow the changed raddle row.

## Merge danger

**Door:** two-way
**Blast radius:** raddle
