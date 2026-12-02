```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fixer's F1 and F2 changes through the code-correctness lens.

No findings.

- **F1 (`internal/planglyph/handle_test.go`, subtest `created with no declaration head`):**
  - The input is a dependency card holding a glyph Create target `sub#Helper` and a Rename `sub#Old` -&gt; `plan:sub#Fresh`. The depending plan renames `sub#Helper` and `sub#Fresh`.
  - `AheadCreates` puts both refs in the scope's `Refs`. Neither gets a declaration head, because the Create is a glyph-only target and `Fresh` is a Rename New side.
  - In `renameOldSymbol`, `plan.Ahead.Declaration(oldRef)` therefore returns false, and `results[oldRef]` is missing with a nil `results`. That reaches the `plan.Ahead.Creates(oldRef)` branch, so each of the two refs gets one `rename-old-unresolved` finding with the "rename it once that dependency merges" detail.
  - The loop asserts the count of two, the check name and the detail on each finding. The gate run passed with exactly those two findings.
  - The fixer's red-check broke the `plan.Ahead.Creates(oldRef)` branch with `false &amp;&amp;`. Both findings then fell back to the generic "did not resolve found" detail, and the subtest failed at `handle_test.go:498`. The break was reverted, and `git diff --stat` showed only the two intended files.
  - If the snapshot-head branch broke so that it always returned a head, a Helper with no head would resolve and yield no finding, so the `len(findings) != 2` check would fail. The test is not vacuous.
  - The subtest drives the real `planparser.AheadCreates`, so the hand-written `AheadScope` stand-in is gone. It builds its own fixtures with `t.TempDir` and shares no state with the parent test's fixtures.
- **F2 (`internal/planparser/handle.go`, `fileUnitRuleApplies` doc):**
  - Only the comment changed, so there is no behaviour or caller to break.
  - The new wording matches `renameOldSymbol`: the Unit comes from the resolved symbol or from the Old glyph parsed against the plan.
  - The comment is consistent and no line is over 120 characters.
- **Production code:** `handle.go` in `planglyph` shows no diff after the restore, so no signature or behaviour changed and no caller is affected.

Throwaway repositories created: none.

Tool calls made beyond my context: 0.
