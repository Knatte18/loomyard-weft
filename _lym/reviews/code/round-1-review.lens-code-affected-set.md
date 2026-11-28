```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the change to `updatePlaces` forces outside the lines it touches. I found nothing to flag.

**Per change, the set I found and whether it is covered:**

1. **`updatePlaces` now clears a gone home before it decides the new home** (`internal/kwinplace/places.go:230-237`).
   - `reportUpdateFrom` builds `HomeGone`, `Fallback` and `Landed` (`internal/kwinplace/flow.go:359-371`). Its inputs are unchanged. With mode off it passes a zero plan with `fallback` false, so a gone home is cleared and the window is rehomed on `Landed`, as before. Covered.
   - `ReportUpdate.HomeGone`'s doc comment (`places.go:131`) still holds. Covered.
   - Planner readers of `Entry.Home` and `OrderKey` (`planner.go:165-217`, `flow.go:302`) only gain the case of an empty home, which they already handle as "no home". Covered.
   - `Settle` (`places.go:91-107`) does not read or clear `HomeGone`. It is not a placement, so the new doc sentences make no claim about it. Nothing to update.
   - `TestUpdatePlaces` (`places_test.go:117-129`) has the existing `GoneHomeIsReplaced` row and the new fallback row. Flow tests `AHomeGoneUnderTheLockWaitsForTheParent` (`flow_test.go:560-580`, expects home d2) and `AParentWithNoDesktopAnchorsAsAFallback` (`flow_test.go:448-458`) assert results the change keeps. Covered.
2. **The `doc.go` package doc and the `updatePlaces` doc comment gain sentences.** A grep of `.md`, `.go` and `.js` files outside `_lym`, `.lym` and `.scratch` for `HomeGone` or "home desktop" found only files inside `internal/kwinplace`. `PATTERN.md` does not mention kwinplace or window placement, so no repository rule document describes this behaviour.
3. **Rubric checks:**
   - Declared PATTERN changes: the directive declares none.
   - Commit messages and departures: there is no `Pattern-Departure:` trailer and no `Loosened-Check:` is needed, since no assertion was widened. The `Root-Cause:` trailer is present; judging it is outside this lens.
   - Stencil wording: the diff touches no stencil.

Tool calls:
- One grep of the repository's docs and code for `HomeGone` and "home desktop", and of `PATTERN.md` for kwinplace. My context did not show whether any doc or rule outside the package describes this behaviour.
