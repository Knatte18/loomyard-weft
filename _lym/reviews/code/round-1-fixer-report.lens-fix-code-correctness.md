```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (F1, F4, F5 and the test edits) through the fix-code-correctness lens.

**Findings**

1. LOW — `internal/boardengine/autonomypage.go`, the new `!modes.RootCells.Read` block.
   - The page prints the "level did not read" notice for any `BeamModes` whose `RootCells.Read` is false.
   - Production reaches it only through `hubgeom/beammodes.go:74-79`, which sets `RootCells` from the real reading. Hand-built values in `internal/boardengine/beammodes_test.go:42` and `:145` may leave `Read` unset, so a page rendered from one would show the notice by accident.
   - The fix adds no test for the notice. If someone breaks the branch, no test fails. The review's F5 asked for a line, not a test, so this is a note, not a defect. I did not read `beammodes_test.go:42` to confirm whether it sets `Read`.

**Checked and correct**

- **F1, `operatorSettles` (`bouncer.go`):** the format string has 10 verbs and the call passes 10 arguments, in order: subject, cells key, level key, quote, verbSuffix, quote, binding cap, quote, verbSuffix, quote.
- **F1, `decideVerbs` (`bouncerdecision.go`):** the second literal has two `%s` and the call passes `verbSuffix` and `autonomyLevelKeyName`. The first literal has no verbs. The prefix `- none while the settlement table's `accept-held` cell for this run reads held` is unchanged, so the existing assertion at `bouncer_escalation_test.go:875` holds.
- **F1, test:** the new `Reason` assertion sits after the `awaitsOperator` early return, and `escalationReason` embeds `operatorSettles`, so it checks the intended text. The fixer's red-check showed the rows failing with the clause removed.
- **F4, `ResolveCells`:**
  - With a place unread and an overridable cell, `UnreadPlace` is set only when the verdict differs from the shipped one, and `Source` is never set. An override equal to the narrowest verdict no longer shows `set in`.
  - With no unread place, the override case works as before.
  - A cell closed to overrides (`allowed == nil`) still falls into the first empty case.
  - `docs/overview` uses `Reading{}`, which has no unread place, so the overview test is unaffected.
  - The fixer's red-check showed the `beamcli` test failing with the old order.
- **F4, `beamcli` test edit:** `acceptHeld["source"]` is read with a `set && != ""` guard, so it works whether or not the JSON key is omitted when empty. The split-out `autonomyTable(readOverrides)` call still covers the `(set in …; shipped orch)` rendering.
- **F6, F7:** comment and doc edits only, nothing to run.

**Further tool calls (1)**
- `grep -rn "BeamModes{\|RootCells" internal` — to see which sites build `RootCells` and so could trigger the F5 notice by accident. My context did not show the callers.

I created no throwaway repositories.
