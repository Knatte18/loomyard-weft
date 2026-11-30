```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the goal points of the amended board entry. The record has no `Added after Discussion` entries.

**Decisions (the goal points under `## Idea`) and the changes that build them**
- **G1: reproduce from a recorded KWin snapshot of the reported state.** No change builds this. `git diff --stat` shows nothing under `internal/kwinplace/testdata/recordings`, and no test loads a recording of the reported B3/B4 state.
- **G2: fix the planner so a desktop never holds more lym windows than its grid tiles.** No change builds this. `Plan`, `Capacity` and `hubWindowsOn` (planner.go:28-251) are untouched. The summary states that capacity was 5×2 but carries no recording or measurement to support it.
- **G3: fix `apply.js` so every lym window on a desktop sits in a zone.** No change builds this. `apply.js` is not in the diff, and summary.md's `## Not covered` says a window moved by hand stays outside the zones.
- **G4: a new window goes to the first desktop from its anchor with room.** C1 builds this partly. It changes which desktop is the anchor, only when the parent has no places entry and exactly one Konsole caption holds its title. Counting forward from the anchor is unchanged.

**Changes and what they trace to**
- **C1: `Request.ParentTitle` and its use.** It covers flow.go:53-55, `placementRequest` setting the title (placewindowchild.go:172,182,203), the `StandInAnchor` no-entry title branch and `onlyWindowTitled` (planner.go:59-94), the call at flow.go:329, and the doc.go line. It traces to G4 (partly).
- **C2: the test rows in `TestStandInAnchor`, `TestFlow_Place` and `TestPlacementRequest`.** These are forced by C1.
- No change lacks a decision, so there is no unrequested scope.

**Findings**

1. BLOCKING · scope · `internal/kwinplace/apply.js`: G3 is not built. The diff leaves `apply.js` alone, and summary.md (`## Not covered`, lines 43-44) concedes that lym windows on a desktop can still sit outside every zone. The goal asks for every lym window on a desktop to sit in a zone. Evidence: diff stat (`apply.js` absent); `_lym/landing/summary.md:43-44`; `_lym/discussion/decision-record.md:23`.
2. BLOCKING · scope · `internal/kwinplace/testdata/recordings`: G1 is not built. No recording of the reported state is added, and no test replays one. The root cause and the capacity figure therefore rest on the summary's own reasoning, not on the reproduction the goal asks for. Evidence: `ls internal/kwinplace/testdata/recordings` shows only the existing `neve-*` recordings; `decision-record.md:23`.
3. MEDIUM · scope · `internal/kwinplace/planner.go:174`: G2 is not built. The diff never changes or checks how `Plan` and `hubWindowsOn` count windows against the grid. The summary closes the question with an untested figure (summary.md:10) and a claim that captions are fixed (summary.md:38-39), neither backed by a test in the diff. Evidence: planner.go:174-251 unchanged; `decision-record.md:19,23`.
4. MEDIUM · scope · `internal/kwinplace/planner.go:64`: G4 is built only for a parent with no places entry. That holds while `known` is false, after the parent wait. The board's observation was that six homed windows were on B3 and the next window was sent past it. A home is written only when the placement had a real (non-fallback) anchor and did not overflow (places.go:288), so those six windows were not placed from a stand-in anchor. The diff does not show that the "skipped a desktop with room" case it fixes is the one the entry reports. Evidence: `internal/kwinplace/places.go:288`; `decision-record.md:6-12`.

No tool calls made; the inherited context held everything this lens needed.
