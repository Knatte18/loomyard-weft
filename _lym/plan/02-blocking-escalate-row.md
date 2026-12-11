# Card 2 — blocking-escalate-row

**Create:**
- `plan:internal/stopclass#ActionBlockingEscalate` -> `const ActionBlockingEscalate Action = "blocking-escalate"`

**Edit:**
- `internal/stopclass#actionOrder`
- `internal/stopclass#actionTable`
- `internal/stopclass_test#TestDecide_ActionRows`
- `docs/overview.md`

**Intent:**
Add the Bouncer's escalation over an open BLOCKING finding as a row of its own (D2).
The constant's doc comment says it is the Bouncer handing a round past its spent budget to the run's parent instead of accepting it.
The row's text is word for word D2's: "hand a round past its spent budget with an open BLOCKING finding, a red gate or an unreadable input to the run's parent instead of accepting it".
Its cells read `none`, `none`, `lym`, and its unread level is `LevelFull`, so an unread level answers `lym` as D2 asks.
It stands in `actionOrder` right after `ActionBudgetAccept`.
No Go asks the row yet; card 3 wires the Bouncer to it.

`TestDecide_ActionRows` gains the row `{stopclass.ActionBlockingEscalate, none, none, lym, lym}`; its completeness check against `Actions()` then holds.
The block between the `lym:autonomy-table` markers in `docs/overview.md` gains the row, rendered as `stopclass.RenderActions` renders it, after the budget-accept row, so `TestOverviewAutonomyTable_MatchesTheRenderer` stays green.
The widened tier0 test adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** one new action row in the leaf table and its overview line; no caller reads the row yet, so no behavior changes.
