---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/places_test.go#TestUpdatePlaces
    summary: The diff now forgets a gone home when the report lands the window on no single desktop, and no row pins that case.
    fix: "In internal/kwinplace/places_test.go, TestUpdatePlaces, add a row after EmptyLandedDesktopSettlesAndKeepsThePlace named GoneHomeIsForgottenWithNoLandedDesktop, with cur: map[string]remembered{\"p\": unsettled(at(\"d9\", 2))}, placed: \"p\", homeGone: true, no landed, and want: map[string]remembered{\"p\": {last: \"d9\", settled: true}}. It fails if the clear at places.go:230-232 is moved back inside the update.Landed != \"\" branch."
---

### [LOW] No row pins forgetting a gone home when nothing landed

**Location:** `internal/kwinplace/places_test.go#TestUpdatePlaces`

**Issue:** The clear at `internal/kwinplace/places.go:230-232` now runs before and outside the `update.Landed != ""` branch.
With `HomeGone` true and `Landed` empty, the entry now ends with no home and order key 0, where the base kept the gone home.
`reportUpdateFrom` reaches this in mode off for a window on several or all desktops (`flow.go:240-241`, `flow.go:376-377`, `flow.go:321-327`).
The nearest row, `EmptyLandedDesktopSettlesAndKeepsThePlace`, has `homeGone` false, so moving the clear back inside the `Landed` branch passes every row.

## Holistic review

- The gate ran on this tree: `lym gate test ./internal/kwinplace`, 122 passed, 0 failed, 2 skipped.
- Combinations of `HomeGone` with the other flags, against the board entry:
  - with a parent anchor (`!Fallback`, `Landed` set), the window takes the desktop it landed on as its new home at the next free key, as at the base (`GoneHomeIsReplaced`, `AHomeGoneUnderTheLockWaitsForTheParent`);
  - with a stand-in anchor, it ends with no home and key 0 (the new row), the case the board entry saw;
  - `Overflowed` with `HomeGone` cannot occur: `Plan` sets `Overflowed` only from a home in the snapshot (`planner.go:166-167`, `planner.go:194`), and `HomeGone` reads the same snapshot (`flow.go:365`);
  - with no landed desktop the home is forgotten (F1).
- The summary says clearing the home leaves placement unchanged, and the code bears this out.
  `Plan`, `targetOrder`, `needsAnchor`, `rehome` and `renumber` treat an empty home exactly as they treat a removed desktop's id.
- `Settle` still keeps a gone home when a placement ends without placing the window (`flow.go:132-133`).
  No window was placed elsewhere there, so the board entry's case does not arise.
  `doc.go`'s "once the window is placed" and the `updatePlaces` comment describe only report-recorded placements, so both stay true.
- The `Root-Cause:` trailer names the defect the diff removes: the clear lived only inside the rehome branch, which `Fallback` skipped.
  The new row fails at the base, which keeps `home: d9, key: 2`.
- Merge danger: `places.json`'s shape is unchanged, it is a never-tracked cache, and only `internal/kwinplace` reads it.
  The `two-way` door and the `kwinplace` blast radius hold.
- PATTERN: the diff touches no rule the constraints list governs, the directive declares no PATTERN changes, and the new row sits in the existing tier-0 test.

## Rejected

- code-scope LOW `decision`, "the diff forgets the home, a third outcome the board entry does not allow": rejected.
  The entry lets the writer either take the used desktop as the new home or state why it does not.
  The diff takes the landed desktop wherever the package takes a home.
  Under a stand-in anchor it states, in `doc.go` and the change description, why the guessed desktop is not taken, and it drops the stale home that the entry reported.
  That fits the entry, so no ruling is needed from the parent.
