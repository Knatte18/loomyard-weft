```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out.

**1. BLOCKING — `internal/boardengine/foreign.go` `Refreshed` (F4 proposal): a plain project judged done by its members stays done for ever.**
- The project now takes `ForeignDone` when `indexes[hub].met(slug)` holds, and `ForeignDone` is sticky: a later read that finds it not met skips `else if entry.State != ForeignDone`.
- `replayforeign.go` `changeForeignWaits` also refuses to move done back to open.
- Unlike a status, "every landing member is done" is reversible. Case: hub `ten` has project P with one landed member, and a second member is filed later, or between two filings of one batch of work.
- `ten`'s own `Dependencies` counts P unmet again. This board keeps the wait ended, posts "landed on its hub's board", and starts the waiter early.
- With the F5 seeding, adding the dependency during such a gap records done at once.
- Possible change: keep stickiness for status-done and for pruned entries only. A project still on the board with no done status should be re-judged each read, and the replay rule needs to match.

**2. MEDIUM — `board.json` `foreign_waits` / `RefreshForeignWaits` (F1 proposal): non-done states now ping-pong between machines.**
- Each dobby refreshes every open ref of the board, not only those it drives, against its own machine's checkout of hub `ten`.
- Case: machine A's checkout is current, and machine B's is stale. A reads handle `T7` where B reads `E2`, or A reads `gone` where B reads `open`.
- Each refresh takes the other's pulled value, overwrites it with its own view, then saves, commits and pushes. This repeats every tick on both machines, and `README.md` flips with it. Only `done` is sticky. The old per-machine cache could not do this.
- With F6, one failed local read on A keeps B's pulled `open`, which clears A's told memory. A then posts the `gone` line to the orch again.

**3. LOW — `RefreshForeignWaits` runs the whole write section (F1 and F2 proposals): a render problem now blocks the done facts and the orch lines.**
- A board that `checkRenders` refuses (a legacy `..` slug, documented in `doc.go` as "every other write is refused before its save") refuses the refresh before the save. No done fact is ever recorded, and the waits stay open. The old `.lym` record was written regardless.
- A render that keeps failing after the save leaves `RenderOwed` set. Every tick then returns an error, so `daemon.foreignWaits` returns early and posts no landed or gone line. Before the fix, the next tick saw `changed == false` and posted them.

No further tool calls; no throwaway repositories created.
