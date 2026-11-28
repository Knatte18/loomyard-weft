---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Fixed as proposed but for the padding assertion. `padding > 0` would fail on a desktop whose tile padding is set to 0, so the test checks that a tiles line carries the padding field. The changed tier3 tests are compiled only."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The directory is made absolute once in the window verb's RunE, not in handTerminalWindow. The default title (terminalWindowTitle) and the window command (placeTerminalWindow) resolve the same relative path and had the same defect. The row covering it is in TestWindowCmd, and the envelope's dir is now absolute."
  - id: F9
    disposition: fixed-differently
    reason: "handTerminalWindow returns errNoHub, not nil, for a checkout in no hub, and the verb then runs the window command itself. A nil return left no process to run a command the checkout's own _lym/config/desktop.yaml may name (internal/configengine/config.go load takes the anchor as base when Board is empty)."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The integration row sends SIGTERM to the child's pid alone, not through runproc.End. End also signals the processes below the child (internal/runproc/end.go planRecords), the window command's group included, so the row would pass with signal.NotifyContext removed. The flow and acquireWithin rows are as proposed."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: `Snapshot.ZoneOf` is gone and the recording test calls `zoneHolding`.
- F2: named constants for the placement and tile keys in `internal/desktophook/config.go`.
- F3: the package doc of `internal/kwinplace` no longer states a rule for other packages.
- F4: the apply contract test places on a 1 by 2 grid and compares line kinds, tiles, zone and tiled; the query test asserts the load answer and the filled window and tile fields.
- F5: `Request.Worktrees` and `ReportUpdate.Worktrees` are functions, called inside the places write; a listing error drops nothing. `placementRequest` therefore no longer fails on a listing error.
- F6: `Settle` and `updatePlaces` leave an entry naming another window unchanged; `updatePlaces` also drops the older window from what it orders.
- F7: `ReportUpdate.HomeGone` rehomes a window whose home desktop is gone.
- F8, F9: see the dispositions above.
- F10: only the placement path gives the window command its own process group.
- F11: `internal/kwinplace` tests run under `gitkit.HermeticGitEnv()`, and the allowlist entry is gone.
- F12 to F16, F20 to F22, F25: the named coverage was added.
- F17: an anchor naming no desktop falls back to the current desktop and gives no home.
- F18: a minimized window keeps its order key.
- F19: a one-row grid sets its column widths a second time. Read in `~/.local/bin/set-tiling-grid.sh`: its one-row branch sets them again. Whether one pass leaves 3 to 5 columns uneven on KWin is still unverified.
- F23: `PATTERN-test-speed` and the plan spec name the desktop session.
- F24: `LeftoverScriptError` carries and wraps the unreadable load state.
- After the round's gate findings: six comments added for F6, F8, F9 and F14 broke a line mid-sentence, and each is now one sentence per line. Only comments changed.

## Verification

- `lym gate test --gate code-burler-fix` passed on the final tree (tier0 and tier1). Its tier2 run, over the first fix tree, passed too.
- `lym gate test --tier 0 ./cmd/lym` passed on the final tree, which runs the guards the round gate skips.
- No tier3 test ran: the changed contract tests are compiled only, and the `apply.js` change is not driven on KWin.

## Self-check

All four forks returned.
The affected-set fork left F1, F6, F7, F11, F13, F14, F21, F22, F24 and F25 without a search of their own.

- fix-code-correctness, MEDIUM, a checkout in no hub ran no window command under placement (F9): fix as proposed.
- fix-consistency, LOW, two docs still promised every entry is settled (F6): fix as proposed.
- fix-consistency, LOW, the file header and verb help contradicted the no-hub branch (F9): fix with own change. The fallback makes the header true again, and the help gained one sentence.
- fix-consistency, LOW, the title and window command still took the relative path (F8): fix as proposed.
- fix-consistency, LOW, the test name no longer described the plain-repository row: fix as proposed.
- fix-proposal, MEDIUM, a checkout in no hub ran no window command (F9): fix as proposed, merged with the correctness finding.
- fix-proposal, LOW, `padding > 0` fails on a desktop with no padding (F4): fix as proposed.
- fix-affected-set, MEDIUM, a checkout in no hub ran no window command (F9): fix as proposed, merged with the correctness finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
