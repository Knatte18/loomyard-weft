```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per-behaviour list**

1. **A gone home under a fallback anchor is forgotten, home and order key together** (`Fallback` true, `Landed` set). The new row `GoneHomeIsForgottenUnderAFallbackAnchor` (`internal/kwinplace/places_test.go:124-129`) pins it.
   - I traced it against the base code: the base condition `(placed.Home == "" || update.HomeGone) && !update.Fallback && ...` is false when `Fallback` is true, so the entry kept `home: "d9", key: 2`.
   - The row wants `home: "", key: 0`, so it fails at the base and passes with the fix.
   - It pins both cleared fields, as its name says.
   - The placed window's own `seen` entry is skipped by the hand-move loop (`places.go:250`) and is not in `sitting` (its home is not `d1`), so nothing else in `updatePlaces` hides the result.
2. **A gone home with a normal anchor still rehomes on the landed desktop** (`HomeGone` true, no `Fallback`, `Landed` set). The behaviour is unchanged by the reordering. Existing tests pin it:
   - the row `GoneHomeIsReplaced` (`places_test.go:117-122`), which wants `at("d1", 0)`;
   - end to end, the flow test `AHomeGoneUnderTheLockWaitsForTheParent` (`flow_test.go:560-580`), which wants home `d2`.
3. **A gone home on an overflowed placement** (`HomeGone` and `Overflowed` both true). No test pins it, and none is needed: `Plan` reports `Overflowed` only when `fromHome` holds (`planner.go:194`), and a gone home makes `fromHome` false (`planner.go:166-167`).
4. **A gone home with an empty `Landed` is now forgotten.** No test pins it; see the finding below.
5. **A window with no home under a fallback anchor still takes none** (`HomeGone` false, `Fallback` true). The behaviour is unchanged. The existing row `FallbackAnchoredWindowTakesNoHome` (`places_test.go:194-200`) pins it.

**Findings**

- **LOW · design · `internal/kwinplace/places_test.go:117-129` (`TestUpdatePlaces`)**
  - Summary: the diff forgets a gone home even when `Landed` is empty, and no row covers that case.
  - The clear at `places.go:230-232` now runs before and outside the `update.Landed != ""` branch at `places.go:233`. With `HomeGone` true and `Landed` empty, the entry now ends with `Home: ""` and `OrderKey: 0`; at the base it kept the gone home and key.
  - This is reachable:
    - `reportUpdateFrom` sets `HomeGone` from the snapshot (`flow.go:365`);
    - with a zero plan it sets `Landed` to `desktopOf(window)` (`flow.go:376-377`), which is `""` for a window on several or all desktops (`flow.go:322-325`);
    - the mode-off path records with a zero plan (`flow.go:240-241`).
  - The nearest row, `EmptyLandedDesktopSettlesAndKeepsThePlace` (`places_test.go:201-206`), has `homeGone` false, so reverting the clear into the `Landed` branch passes every row.
  - Fix: add `homeGone: true` to a copy of that row, and want `{settled: true}` with the last desktop kept.

Tool calls: none; the inherited context held everything this lens needed.
