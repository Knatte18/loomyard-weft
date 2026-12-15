```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the board entry (code-scope lens).

**Decisions.** The answer key is a decision record alone, with no `Added after Discussion` entries and no rulings.

- G1: the orch is told that its `defer` of a hard or requested cycle was refused.
- G2: the note gate allows for the extra turn the watcher's mail starts.
- G3: the following `/clear` or `/compact` allows for that mail and turn.
- G4: the run picks the way to tell the orch. This is a freedom, not a separate deliverable.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | `readReplies` records a refusal as owed for a non-soft `defer` with the note unwritten (`watcher_replies.go`) | G1 |
| 2 | `postDeferRefusal`, and the branch in `tickHandoff` that calls it | G1, G4 |
| 3 | `DeferRefusal` type and `State.DeferRefusal`, with resets in `toIdle` and `ResetForFreshLaunch` | G1, G2; the resets are forced by the new field |
| 4 | Stencil `orch-template-defer-refused.md`, its registration, and `RenderDeferRefusal` | G1, G4 |
| 5 | `settleDeferRefusal`, read branch: the gate waits for a turn end after the read | G2 |
| 6 | `settleDeferRefusal`, unread branch: the refusal is withdrawn before the next step | G3 |
| 7 | Resume-line bookkeeping in `settleDeferRefusal` | Forced by 6, since the withdraw is receiver-wide |
| 8 | `RequestID` now names the newest mail asking for the note, with the `RequestID` and `RequestReadAt` comments reworded | G1; a `defer` of the refusal is refused too |
| 9 | The `written` check now runs before the trigger check | Forced by 1. A hard cycle with the note written still ignores the `defer`, and the soft outcome is unchanged |
| 10 | Reply handling moved from `watcher.go` to `watcher_replies.go` | Forced by `PATTERN-file-length`: `watcher.go` is ratcheted and may only shrink |
| 11 | Ratchet entry lowered from 1213 to 1153 | Forced by 10; it matches the file's current line count, so the limit is tightened |
| 12 | `orch-role.md` sentence on a refused `defer` | G1; it keeps the role text true |
| 13 | `doc.go`, the `prompt.go` header, and the `sendStep` and `tickHandoff` comments | Forced by 1, 2, 5 and 6 |
| 14 | `fakecreel_test.go`: `Withdraw` removes unread posts | Forced by the tests of 6 |
| 15 | `watcher_replies_test.go`, and the renamed and extended defer test in `watcher_test.go` | Tests of G1 to G3 |

**Decisions to changes**

- G1: 1, 2, 3, 4, 8, 12, 15.
- G2: 3, 5, 15.
- G3: 6, 7, 14, 15.
- G4: 2, 4. Creel mail was chosen.

No change is without a decision, and no decision is without a change. Soft-cycle `defer` handling keeps its behaviour. The commit carries no `Pattern-Departure:` trailer, and I found nothing in this lens that needs one.

**Findings:** none.

**Tool calls:** none.
