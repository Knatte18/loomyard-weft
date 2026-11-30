---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/kwinplace/testdata/recordings
    summary: The entry asks to reproduce the reported state from a recorded KWin snapshot; the diff adds no recording and no test that replays one.
    fix: "Add a recording of the reported state under internal/kwinplace/testdata/recordings (desktop B3 holding five lym windows, three tiled 1x3 and two loose, one run window on B4, and the places.json the board entry quotes with six worktrees homed on B3), and a test beside recordings_test.go that loads it and runs Plan for the next window (p0-is-the-hub-beam-value) over it, asserting the target is B3. Unverified: whether a snapshot of that state was captured on the machine; if none exists, the recording has to be made there with the existing neve-* recordings' tooling, which this review did not read."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/kwinplace/apply.js
    summary: The entry asks that every lym window on a desktop sit in a zone; the diff leaves apply.js and the grid alone, and the change description concedes that windows outside any zone stay there.
    fix: "site not found — Make a desktop's lym windows all sit in a zone after a placement or regrid touches that desktop, including windows that reached it without a placement: find from the F1 recording why apply.js tiled only three of the five windows on B3, and fix that cause in apply.js or in the zones Plan hands it. Then delete the first bullet of `## Not covered` in _lym/landing/summary.md. Add a test row driving the recorded state through the flow that asserts every hub window on the target desktop is named in the applied Zones."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/landing/summary.md
    summary: The root-cause account does not explain the observations it claims to; a home is written only for a placement that neither fell back nor overflowed, so the six windows homed on B3 were not placed from the stand-in anchor the diff changes, and the 5x2 capacity and the fixed-caption claims carry no measurement.
    fix: "Rewrite the opening and `## Design decisions` of _lym/landing/summary.md to claim only what the diff and the F1 reproduction show: state that the stand-in anchor change explains the window sent to B4 with no home (consistent with places.go:288, where Fallback leaves no home), and drop the claims that it explains the overfull B3 and the loose windows, or back them with the reproduction. Replace the 2560x1440 / 5x2 figure with the output geometry and tile sizes read from the recording, or drop it. Mark the caption claim (Konsole's tabtitle keeps the caption fixed) as unverified unless a test or recording shows it."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/kwinplace/planner.go#Plan
    summary: The entry asks the planner to never let a desktop hold more lym windows than its grid tiles; the diff neither changes nor checks how Plan and hubWindowsOn count a desktop's windows against capacity, including the board's suspect of a window whose caption no longer matches its entry.
    fix: "Using the F1 recording, add a test that runs Plan over the reported state and asserts it never targets a desktop whose counted hub windows already reach Capacity(...).Rows*Cols, with one row where a hub window's caption no longer contains its entry's title. If that row fails, change hubWindowsOn to count such a window (for example by PID with the Konsole resource class when the title no longer matches); if it passes, the summary says so with the test's name instead of the unmeasured caption claim."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedcli/placewindowchild_integration_test.go:307
    summary: TestPlacementRequest checks the parent title only by an ORCH prefix and a root suffix, and has no row whose parent is a beam, so a wrong shortname or handle, or titling the prime instead of the parent, still passes.
    fix: "Replace the HasPrefix/HasSuffix check with exact equality against a literal built from the hub fixture's recorded shortname, `ORCH [<shortname>:P0] root`, read once from the fixture with fabricengine.ReadShortname. Add a row for a task under a beam whose wantParentTitle is the beam's literal title `ORCH [<shortname>:<beam handle>] <beam slug>`. Unverified: that hubforge can add a beam with a board handle in this test; if it cannot, add only the exact-equality change."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/planner_test.go:116
    summary: No TestStandInAnchor row pins the no-entry branch's check that the titled window sits on one desktop; dropping it returns "" for a titled window on every desktop and every row still passes.
    fix: "Add a row to TestStandInAnchor: name TheCurrentDesktopWithNoEntryAndTheTitledWindowOnEveryDesktop, windows a copy of orch with Desktops d1, d2 and d3, places Places{}, want d1."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/kwinplace/places.go:173
    summary: The ReportUpdate.Fallback doc says the window was anchored on the current desktop, while a stand-in anchor is now also the parent's titled window's desktop, its shown window's or its home.
    fix: "Change the comment at internal/kwinplace/places.go:173 to: `// Fallback reports that the window was anchored on a stand-in for its parent's unknown place.`"
---

### [BLOCKING] No reproduction from a recorded KWin snapshot

**Location:** `internal/kwinplace/testdata/recordings`
**Issue:** The board entry's `## Idea` opens with reproducing the reported state from a recorded snapshot. The diff adds no recording and no test that replays one, so the chosen cause rests on reasoning alone.

### [BLOCKING] Loose windows on a desktop are left out of its zones

**Location:** `internal/kwinplace/apply.js`
**Issue:** The entry asks that every lym window on a desktop sit in a zone and names `apply.js` as a change site. The diff does not touch `apply.js` or the grid, and `## Not covered` in the change description states that a window moved by hand stays outside the zones. Why `apply.js` tiled three of five windows on B3 is not answered.

### [MEDIUM] The root-cause account claims more than the evidence shows

**Location:** `_lym/landing/summary.md`
**Issue:** `places.go:288` writes a home only when the landing neither fell back nor overflowed, so the six worktrees homed on B3 were placed from a known anchor or their own home, not from the stand-in anchor this diff changes. The account explains the window sent to B4 with no home, which matches the `Fallback` path, but not the overfull B3 or the three-tiled-two-loose layout. Its claim that windows were moved there by hand has no evidence in the diff. The 5x2 capacity figure is not measured from the reported screen, and the claim that captions never change is not tested. The `Root-Cause:` trailer names a real defect the diff fixes, so this finding is about the account, not the trailer.

### [MEDIUM] The planner's capacity count is left unchecked

**Location:** `internal/kwinplace/planner.go#Plan`
**Issue:** The entry asks that no desktop hold more lym windows than its grid tiles, and names the suspect that `hubWindowsOn` misses a window whose caption changed. The diff leaves `Plan`, `Capacity` and `hubWindowsOn` unchanged and dismisses the suspect with an untested claim.

### [LOW] The parent title assertion is loose and misses a nested parent

**Location:** `internal/reedcli/placewindowchild_integration_test.go:307`
**Issue:** A prefix and suffix check admits any shortname or handle, and with only the prime as parent, titling the prime instead of `parent` in `placementRequest` passes too.

### [LOW] The no-entry branch's one-desktop check is unpinned

**Location:** `internal/kwinplace/planner_test.go:116`
**Issue:** The entry branch has `TheParentsHomeWhileItsWindowIsOnEveryDesktop`; the no-entry branch has no row for a titled window on every desktop, so removing `desktopOf(window) != ""` at `planner.go:67` goes unnoticed.

### [NIT] The Fallback field doc names only the current desktop

**Location:** `internal/kwinplace/places.go:173`
**Issue:** The doc was already narrower than the stand-in chain, and the diff adds a further stand-in it does not cover.

## Rejected

- code-correctness NIT that the `StandInAnchor` doc omits the every-desktop case: the doc's first sentence already limits the anchor to "the one desktop the parent's window sits on when KWin shows it", so the case is stated.

Ruled not a defect after checking:

- Title identity: `placementRequest` calls `boardengine.ConsoleWindowTitle` with the same `primeName` the launch sites pass (`machinecli/start.go:371`, `reedcli/window.go:92`), so the prime's title is `ORCH [<shortname>:P0] root` at both ends. No title shape `worktreeWindowTitle` makes contains another hub's prime title or extends this one, since a task's has no `ORCH` lead and a beam's carries its own handle.
- Merge danger: the diff changes no record format, config meaning or outward push, so `two-way` holds. The `kwinplace` blast radius covers the `reedcli` change, which only feeds the placement request.

## Focus departures

- Focus: "Check the claims on capacity, parent-wait behaviour, fixed captions and hand-moved windows against the code and whatever evidence the diff carries." The fixed-caption claim depends on Konsole's runtime handling of the `tabtitle` profile property. This round could not drive a KDE session to check it, so F3 and F4 name it as unverified rather than rule on it.
