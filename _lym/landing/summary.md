# Send a count, not every name, when a run's stencils changed

After an update of lym during a long run, the run's parent orch got a mail that named every stencil changed since the run started, often more than 50.
The mail asked for nothing, and the list filled the orch's context and the operator's pane.

The mail is now one short line that names no stencil:

```
loom <slug>: stencils changed since the run started: 12, by hand: 1; list them with "lym stencil changed <slug>"
```

It is sent only when at least one of the stencils was edited or removed by hand.
Changes that come from a lym update alone send no mail.

The new command `lym stencil changed <slug>` prints the list on demand, from any worktree of the hub.
Each entry has `by_hand`, which is false for a copy lym wrote itself.

Closes #546

## Design

- A changed copy counts as written by lym when its body matches the hash in its own stamp.
  `stencilstore.ChangedPins` now returns this beside each name.
- The command compares the hashes the run recorded at its start with the installed copies, so a run already in flight can be listed too.
  Nothing new is written to the run's records.
- The `stencils_changed` field that `lym loom start` and `lym loom resume` print is unchanged.
  It still lists every name, also after an update that sends no mail.

## Tests

There is no new test function or test file.
The existing tables for the notice and for `ChangedPins` have new rows, and the stencil command's hub scenario now also runs `changed`.

## Merge danger

**Door:** two-way
**Blast radius:** loom
