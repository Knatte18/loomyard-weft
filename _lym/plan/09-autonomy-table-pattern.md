# Card 9 — autonomy-table-pattern

**Create:**
- `pattern/PATTERN-autonomy-table.md`
- `plan:internal/stopclass_test#TestAutonomyLevels_ComparedOnlyInStopclass` -> `func TestAutonomyLevels_ComparedOnlyInStopclass(t *testing.T)`

**Extends:**
- `PATTERN.md`

**Uses:**
- `internal/stopclass#Decide`

**Intent:**
Declare and enforce `PATTERN-autonomy-table`, now that cards 4, 5 and 8 leave no Go branch comparing a level outside `internal/stopclass`.

`PATTERN.md` gains this entry line under `## Shed and loom`, after `PATTERN-run-fsm`:

```
- `PATTERN-autonomy-table` — Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table; Go branches ask it and the orch's autonomy text renders it. (test) — [background](pattern/PATTERN-autonomy-table.md)
```

`pattern/PATTERN-autonomy-table.md` (new) states the rule and why: one table answers per action and level, so a branch that compares levels itself can drift from it;
a site whose action the table lacks gets a row with today's behaviour in the same change; a refusal names the table's verdict and its way forward;
the role file and the overview render the table, the overview's block checked by `TestOverviewAutonomyTable_MatchesTheRenderer`;
and the test below enforces the Go half.

`plan:internal/stopclass_test#TestAutonomyLevels_ComparedOnlyInStopclass` (tier0, about 3 seconds added) walks the repository's production Go files through `scankit.Walk`, outside `internal/stopclass`, and parses each.
It fails on a `==` or `!=` with an operand, or a `switch` case expression, that names one of `stopclass`'s `LevelOff`, `LevelHalts` or `LevelFull`, or `beamsetting`'s or `dobbyengine`'s `AutonomyOff`, `AutonomyHalts` or `AutonomyFull`, naming file and line.
A map keyed by level, `slices.Index` over `stopclass.Levels` and `slices.Contains` over the levels are no comparison, so the toggle, the launch lines and the config check pass.
It reports how many files it scanned and fails on none, as the other scankit enforcement tests do.
Each failure names its way forward: ask `stopclass.Decide` for the action's verdict instead of comparing the level, and add the action's row to the settlement table when it has none.

**ImpactSummary:** One new PATTERN entry with its background file and one tier0 scan test in `internal/stopclass`; no production code changes.

**Commit:** 9: Add PATTERN-autonomy-table and its enforcement test
