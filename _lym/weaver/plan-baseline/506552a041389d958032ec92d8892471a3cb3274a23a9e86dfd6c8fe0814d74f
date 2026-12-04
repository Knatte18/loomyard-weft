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
It states the bound of that test, which parses without type information:
the scan catches only the three match forms below, and any other comparison of a level is held by review.
Such comparisons include one of two level-typed variables, one of a constant the first form does not list, whatever the other operand is called,
one of a level string literal with an operand not named for a level, and one of a level with a call result.
They also include a `slices.Contains` or `slices.Index` over a list holding none of the listed level constants, and a call such as `strings.EqualFold`.

`plan:internal/stopclass_test#TestAutonomyLevels_ComparedOnlyInStopclass` (tier0, about 3 seconds added) walks the repository's production Go files through `scankit.Walk`, outside `internal/stopclass`, and parses each.
`scankit` parses without type information, so the scan matches on syntax, naming file and line for each of:
- a `==` or `!=` with an operand, or a `switch` case expression, that names one of `stopclass`'s `LevelOff`, `LevelHalts` or `LevelFull`, or `beamsetting`'s or `dobbyengine`'s `AutonomyOff`, `AutonomyHalts` or `AutonomyFull`;
- a `==` or `!=`, or a `switch` case expression, one of whose operands is a string literal naming a level (`off`, `halts`, `full`, `true`, `false` or `unattended`) while the other, or the switch tag, is a conversion to `stopclass.Level` or `dobbyengine.AutonomyLevel`, or an identifier, or a selector's last name, that is `level`, `Level`, `autonomy` or `Autonomy` or ends in `Level` or `Autonomy`;
- a `slices.Contains` or `slices.Index` whose list is a composite literal holding one of the level constants above.
A map keyed by level, and `slices.Index` or `slices.Contains` over `stopclass.Levels()` or `beamsetting.AutonomyValues()`, are no comparison, so the toggle, the launch lines and the config check pass.
The test holds one table of parsed snippets, a row per matched form and per allowed form, beside the walk over the repository.
It reports how many files it scanned and fails on none, as the other scankit enforcement tests do.
Each failure names its way forward: ask `stopclass.Decide` for the action's verdict instead of comparing the level, and add the action's row to the settlement table when it has none.

**ImpactSummary:** One new PATTERN entry with its background file and one tier0 scan test in `internal/stopclass`; no production code changes.

**Commit:** 9: Add PATTERN-autonomy-table and its enforcement test
