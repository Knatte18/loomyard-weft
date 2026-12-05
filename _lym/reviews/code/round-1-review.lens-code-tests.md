```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour, I looked for the test that would fail if it broke.

**Critical behaviours and the tests that pin them**
1. The area file round trip keeps `window_placement`, so a rewrite loses nothing. Pinned by `TestFile`'s round-trip subtest, which writes `WindowPlacement: "next"` and checks the whole `File` (`internal/areaengine/file_test.go:24-45`).
2. An area file with no `window_placement` places with `same`. This is the fix itself: before it, the default was `off`. Pinned by `TestFile`'s row `NoWindowPlacementPlacesFromTheSameDesktop` (`file_test.go:89`).
3. The supervisor's window function hands the mode to the placement child as `--placement <mode>`. Pinned by `TestHostWindow/KonsoleAndThePlacementChildTakeTheTitleAndTheName` (`internal/areacli/hostexits_test.go:77`).
4. `supervise` passes `file.PlacementMode()` to `wireHostExits`. No test reaches it; `supervise` is not under test. This is a one-line handoff, so it is not reported as a finding.
5. `place-window` places with the `--placement` value. That means `hostPlacementRequest` sets `Request.Mode` and `ModeOf` from `window.mode`, no longer from the desktop template's `off`. This is the defect the `Root-Cause:` trailer names. **No test** pins it: no test file reaches `place-window`'s request, `hostPlacementRequest` or `placeHostWindow`, per the grep below.
6. `LoadFile` refuses an unknown mode. Pinned by the `UnknownWindowPlacement` row in the refused table (`file_test.go:67`). It is a refusal, so it is not critical either way.

**Findings**

- **MEDIUM, design.** Location: `internal/areacli/placewindow.go:111-128` (`hostPlacementRequest`).
  - Summary: no test fails if the placement request stops taking its mode from `--placement`, so the fixed bug could return unseen.
  - Detail: this is the root-cause path. If `Mode` or `ModeOf` were wired back to a constant, every test would still pass. `TestHostWindow` stops at the child's arguments, and `TestFile` stops at `PlacementMode()`.
  - Fix: add an assertion that `hostPlacementRequest(stateDir, placedWindow{mode: "next", ...})` returns `Mode == "next"` and `ModeOf(x) == "next"`. Expose it through `export_test.go` and put it in the existing `TestHostWindow`, or in a broad test of the verb.
  - Evidence: `placewindow.go:120-122`; the grep found only `file_test.go` and `hostexits_test.go`.

- **LOW, consistency.** Location: `internal/areaengine/file_test.go:83-106` (the `placements` table).
  - Summary: the narrow two-row table could live in the broad round-trip subtest.
  - Detail: the round-trip subtest could assert `got.PlacementMode() == "next"`, which pins that a set mode passes through. That covers `WindowPlacementOffIsKept`. The absent-key case could then stay as the one remaining `PlacementMode` check, with no separate table loop.
  - Fix: drop `WindowPlacementOffIsKept` and fold the pass-through check into the round trip.
  - Evidence: `file_test.go:24-45` and `file_test.go:88-90`.

I created no throwaway repositories.

Tool calls:
- One grep of `*_test.go` under `internal` and `cmd` for `place-window`, `PlacementMode`, `wireHostExits` and `hostPlacementRequest`. My context held no list of the tests that reach the placement child's request or the supervisor's handoff.
