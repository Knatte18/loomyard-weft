---
verdict: BLOCKING
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: scope
    location: internal/kwinplace/apply.js
    summary: "The entry asks that a desktop never hold more lym windows than its grid tiles and that every lym window on a desktop sit in a zone; the diff makes neither change. The recorded grid build (neve-apply-over-capacity, run 702b70de123c) shows the cause: B3 held seven hub windows, the grid was cut to the 1x4 capacity, and three windows were left loose. The cut is in internal/kwinplace/retile.go#gridOrder, whose doc says windows past capacity get no zone."
    fix: "Two choices, the first being what the entry's own two asks imply together. (a) Change internal/kwinplace/retile.go (planRetile/gridOrder) and the placement path in internal/kwinplace/planner.go#Plan so that when a desktop holds more of the hub's windows than Capacity(...).Rows*Cols, the windows past capacity (the highest order keys, unhomed ones last) are moved to the next desktop with room and zoned there, instead of being left outside the grid; then no desktop keeps more hub windows than it tiles and every hub window on a touched desktop sits in a zone. Add a test in internal/kwinplace/recordings_test.go that reads run fdba7f37b488 of neve-query-over-capacity/journal.txt (seven hub windows on B3, capacity 1x4), plans the retile over it, and asserts no desktop's applied zones exceed four and every one of the seven windows is named in some desktop's zones. Delete the first bullet of `## Not covered` in _lym/landing/summary.md. (b) Accept the gap: the change is not made in this task, and the scope narrowing needs a parent entry in the decision record, which this fixer cannot write. Unverified: whether planRetile already has a path that moves a window to another desktop (its `moving` set suggests one); this review read only its signature and gridOrder's cut at retile.go:418."
prior:
  - id: F1
    status: resolved
    answer: "neve-query-over-capacity holds run 488818c1ef66 with B3 at five hub windows, three in a 1x4 grid and two loose, and run f62ded807de3 with six; TestRecordings_PlanPassesADesktopOverCapacity replays both through Plan. Expecting B4 is right: Capacity of the recorded 2293x960 output at 500x600 is 1x4, so B3 was full by the planner's count."
  - id: F2
    status: open
    answer: "The cause the fixer found is in kwinplace code, not outside it: retile.go#gridOrder truncates the zones to capacity and leaves the rest loose. The entry asks both that no desktop exceed its tiles and that every window sit in a zone, which together pick moving the excess off the desktop; carried as F1."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
    answer: "The test over the recorded states shows Plan never targets a full desktop, and every caption on B3 in the recordings still holds its launch title, so the suspect does not apply to the reported state. The remaining overfull desktop, reached without a placement, is carried under F1."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
---

### [BLOCKING] Overfull desktops and loose windows are left unfixed

**Location:** internal/kwinplace/apply.js (the cut that leaves windows loose is internal/kwinplace/retile.go#gridOrder)

**Issue:** The board entry's `## Idea` asks for three outcomes: no desktop holds more lym windows than its grid tiles, every lym window on a desktop sits in a zone, and a new window goes to the first desktop from its anchor with room.
The diff delivers the third, which `Plan` already did, and changes the stand-in anchor.
The first two are still open, and the change description says so under `## Not covered`.
The new recordings pin down the cause.
In `neve-query-over-capacity` run `fdba7f37b488`, B3 holds seven of the hub's windows.
In the grid build `neve-apply-over-capacity` run `702b70de123c`, apply.js was handed rows 1, cols 4 and tiled four of them, which left `009bd3c7`, `a00b4684` and `10c0eee5` outside any zone.
`gridOrder` cuts the zones at `retile.go:418` (`zones = zones[:min(len(zones), capacity.Rows*capacity.Cols)]`), and its doc says windows past the capacity get none.
That is code in this package, so the fixer's reason for deferring, that the cause lies outside apply.js, does not hold.
The entry already makes the choice the fixer left to the parent: since a desktop may not hold more than it tiles, the windows past capacity move to the next desktop with room.
No `Added after Discussion` entry narrows the scope.

## Focus checks

- Reproduction: the recordings hold the reported state.
  Run `488818c1ef66` has B3 at five hub windows, three tiled in a 1x4 grid and two loose, and run `f62ded807de3` has six.
  Neither recording shows a run window on B4, since B4 is empty in both.
  The operator saw that window after the 12:37 placement, which no recording covers.
  `source.yaml` names the journalctl capture.
  The data has quirks a hand-written file would not: window `1539c39c` sits in both B3's and B5's tiles, and frames do not match their tiles.
  These read as a machine capture, but this review cannot check them against the machine's journal.
  The places entries in the test are built by hand, as its doc says.
- Zones: not met; see the finding.
  `## Not covered` names the overfull desktop and hand-moved windows, so it does not hide any ask, but it lists an ask the entry makes as out of scope.
- Capacity: `Plan` skips a desktop whose `hubWindowsOn` count reaches capacity, and the recording test shows B3 passed at both times.
  A window whose caption lost its title is not counted.
  The recordings show no such window, so this is not the reported cause.
- Change description: its claims about the 2293×960 output, the 1x4 capacity, the five and six windows, the missing ORCH window and the launch-title captions all match the recordings.
  Its claim that the placement at 12:31 went to B4 with no home matches `places.go:288`.
  A later report can rehome a window seen on another desktop (`places.go:306-311`), which fits the entry's B3 home for `kwinplace-shared-desktop-hubs`.
- Tests and docs: `TestPlacementRequest` compares exact titles for the prime's child and for a beam member.
  `TestStandInAnchor` pins the one-desktop check (row `TheCurrentDesktopWithNoEntryAndTheTitledWindowOnEveryDesktop`).
  The `ReportUpdate.Fallback` doc covers every branch of `StandInAnchor`.
  `lym gate test ./internal/kwinplace` passed at tier 0.
