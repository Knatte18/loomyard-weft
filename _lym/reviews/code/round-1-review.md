---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/areacli/placewindow.go#hostPlacementRequest
    summary: no test fails if the placement request stops taking its mode from --placement, the path the Root-Cause trailer names as the defect
    fix: "In internal/areacli/export_test.go (package areacli) add `var HostPlacementRequest = hostPlacementRequest` and a constructor or exported alias that lets the external test build a placedWindow with mode \"next\", worktree and pid set (placedWindow is unexported, so add e.g. `func PlacedWindow(pid int, worktree, title, mode string) placedWindow { return placedWindow{pid: pid, worktree: worktree, title: title, mode: mode} }` in export_test.go). In internal/areacli/hostexits_test.go, inside TestHostWindow, add a subtest that calls HostPlacementRequest(t.TempDir(), PlacedWindow(1, \"w\", \"t\", \"next\")) and asserts Mode == \"next\", and ModeOf(\"other\") returns \"next\" with a nil error. Unverified: that the assertion fails once Mode is wired back to a constant; check it by setting Mode to \"off\" locally and running the test."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "the Merge danger door is called two-way, but the diff adds a key to the area file, which every lym binary reads with KnownFields(true), so an older binary refuses a file that carries window_placement"
    fix: "In _lym/landing/summary.md, under `## Merge danger`, change the line `**Door:** two-way` to `**Door:** one-way`. Leave `**Blast radius:** area` as it is."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/placewindow.go#placeWindowCmd
    summary: a supervisor started before a deploy of this change starts the new binary's place-window without --placement, so cobra refuses the required flag, and the window is neither placed nor recorded until the area restarts
    fix: "In placeWindowCmd, register --placement with the default `areaengine.File{}.PlacementMode()` in place of \"\", and drop placementFlag from the list passed to MarkFlagRequired. A call from a supervisor that passes no --placement then places with same and records the window. Update the Use line to show the flag as optional, e.g. `[--placement <mode>]`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1074
    summary: "the manual check tells the reader to run `lym reed window <worktree>`, but the verb takes the worktree's directory, `window <worktree-dir>`"
    fix: "In docs/overview.md, in the manual-check line that runs lym reed window from a pane of the hub's server, replace `<worktree>` with `<worktree-dir>`."
---

The diff takes the board entry's first route: it turns placement on for the area's windows.
It adds `window_placement` to the area file, `same` when the key is absent.
The supervisor reads the key at start and passes it to the placement child by flag,
and `docs/overview.md` says how the live check is run by hand.
Both goal points are built.
The default, the validation, the read at start, the hand-off and the child's use of the mode are correct on every path the forks and I traced.
For an area window, `same` and `next` place alike, as the docs say (`internal/kwinplace/planner.go:198`, the prime branch).

### [MEDIUM] The placement request's mode source is unpinned by any test

**Location:** `internal/areacli/placewindow.go#hostPlacementRequest`

**Issue:** The commit's `Root-Cause:` trailer names the request's mode source as the defect.
`TestHostWindow` stops at the child's arguments, and `TestFile` stops at `PlacementMode`.
If `Mode` or `ModeOf` went back to a constant `off`, every test would still pass.
This is a fixed behaviour that broke before, so per the rubric's test-economy rule it needs a test, at MEDIUM.

### [MEDIUM] Merge danger calls the door two-way though the area file format changes

**Location:** `_lym/landing/summary.md`

**Issue:** `LoadFile` decodes with `KnownFields(true)` (`internal/areaengine/file.go`, `LoadFile`).
Every area verb a lym binary runs on the host goes through it: start, stop, show, attach, deploy, measure and supervise.
A binary built before this change refuses an area file that holds `window_placement`.
The rubric treats a two-way call on a change to a format another binary reads as a finding.
The blast radius `area` covers what can break.

### [LOW] Version skew between a running supervisor and the placement child's binary

**Location:** `internal/areacli/placewindow.go#placeWindowCmd`

**Issue:** The supervisor starts `place-window` from `selfexec.LymBinary`, which is `os.Executable`.
Nothing in `lym area deploy` restarts the supervisor.
After a deploy, a supervisor started on the old build calls the new binary without `--placement`.
Cobra then refuses before `placeHostWindow` runs, so `recordUnplacedHostWindow` never records the window,
which every other failure path of the verb does.
The window still opens, so the harm is transient.

### [LOW] The overview's manual check misnames the reed window argument

**Location:** `docs/overview.md:1074`

**Issue:** `internal/reedcli/window.go:127` declares `Use: "window <worktree-dir>"` with exactly one argument, a directory, not a worktree name.

## Rejected

- code-scope LOW, the `window_placement` key as unrequested scope: the board entry offers "placement on" and "placement stays off" as its two outcomes, and the placement child may read nothing under the hub, so the area file is the only place a host-side mode can come from. A key that defaults to on and lets the operator keep it off completes the first route; it is not a separate request.
- code-tests LOW, fold the `placements` table into the round trip: the two rows already sit inside the broad `TestFile` as one table. The `WindowPlacementOffIsKept` row pins `PlacementMode` passing a set value through, which the round trip's field comparison does not check, so it duplicates no existing assertion.
