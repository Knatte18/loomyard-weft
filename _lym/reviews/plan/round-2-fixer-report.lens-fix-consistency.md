```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-2 fix to cards 9 and 4 agrees with the sibling cards and cross-references around it.

**F-a — MEDIUM** — card 9 Intent, new sentence: "meanwhile the module writes no tick record, so creel's fallback sweep moves its posts to the orch as at `off`."
The sentence names the wrong trigger for the fallback, and that trigger never fires here.
Evidence:
- Card 4 says `Store.fallBackLocked` moves a candidate when its `Marked` time, or its `Posted` time if it has no mark, is `FallbackAfter` or more before `now`. The tick record plays no part.
- Card 9's `Tick` runs every step even when an earlier one fails ("each step's failure logged once per episode and the rest still run").
- Step 3 still runs `MarkHeld` on every original in the relay record and every id in `Sent`. So while the read handler keeps failing, the module keeps marking its posts, and the sweep never moves them.
- So the new text says the stuck module is covered by the fallback, but by card 4's own rule it is not. The new text also contradicts card 4's Intent ("once the module holding it stops tending it").

**F-b — LOW** — card 4, the changed `eventFellBack` sentence now pins the id in `ID` so `Store.Log` filtered by that id shows the event. Its twin, `eventMarked`, still has no such statement: "Each marked id gets an `eventMarked` record".
Card 9's new retry bound reads `marked` lines in the log filtered by the original's id. That bound needs `eventMarked` to carry the id in `ID` too. Card 4 leaves the field unstated for that event, though it now states it for its sibling.

Tool calls:
- One grep of `_lym/plan/0*.md` for relay-drop, `fell-back` and `marked` wording, to find sibling text my context did not show.
