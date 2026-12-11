---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed skip is in. The proposed form also kept the skip of a window on its home, which leaves LastDesktop at the overflow desktop after the window is dragged home, so a later move back there would be ignored. A window seen back on its home is now recorded as last seen there, in a tile or not."
  - id: F2
    disposition: fixed-differently
    reason: "The entry's own window is preferred as proposed. The proposed fallback also fired while that window was still open (its client switched away), which keeps the harm the finding names, so the fallback now applies only once the window the entry names is closed."
  - id: F3
    disposition: fixed-differently
    reason: "The ctx check sits inside the error branch. The proposed early return before it would also drop the log lines of windows already written."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed stub calls RecordOpen alone, which unsettles the entry, so the row stays green with the PID check removed. The stub now settles the newer window too."
  - id: F6
    disposition: fixed-differently
    reason: "The early return is in. As proposed it made a read that asked KWin nothing count as a recovery of a failing read, so RecordMovedHomes now also returns whether it queried."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- `internal/kwinplace/homeread.go`, `doc.go`, `homeread_test.go`: F1, F2, F4, F5, F6.
  `planMovedHomes` and `movedHome` are renamed `planMovedWindows` and `movedWindow`, since they now also carry a return home.
  The `AModeThatDoesNotReadKeepsItsHome` stub fails for `t1` alone, so the row still reaches the plan's mode check behind the early return.
- `internal/reedcli/homeread.go`: F3, and the F6 recovery signal.
- `docs/overview.md`: F7.
- `_lym/landing/summary.md`: F8, and the behaviour changes above. `lym loom validate-description` passes.

`lym gate test ./internal/kwinplace ./internal/reedcli` passed, and `lym loom lint-comments` passed.

Red checks, each through `lym gate test --tier 0 ./internal/kwinplace -- -run 'TestFlow_RecordMovedHomes'`, with the code restored and `git diff` empty afterwards:

- `AWindowStandingWhereItWasLastPutKeepsItsHome` rehomed to B2 without the last-desktop skip.
- `AWindowInATileOfAnotherDesktopIsHomedThere` saved order key 2 instead of 1 without the renumber.
- `TheEntrysOwnWindowDecidesOverAnEarlierClient` rehomed to B0 without the PID preference.
- `AnEntryThatTookANewerWindowDuringTheReadIsLeftAlone` rehomed to B2 without the PID check alone.
- `AModeThatDoesNotReadKeepsItsHome` rehomed to B2 with the mode error ignored.
- `AWindowSeenBackOnItsHomeIsRecordedThere` kept last desktop d3 with the untiled-at-home exception removed.
  `AWindowInATileOfItsHomeKeepsIt` and this row also reported a rehome with the home branch of the write removed.
- `AnotherTerminalBesideTheEntrysOpenWindowKeepsItsHome` rehomed to B0 without the open-window check.
- `AClientWhoseProcessShowsSeveralWindowsKeepsItsHome` rehomed to B2 without the single-window check.

The F3 branch, the F6 early return and the recovery signal have no test.

## Self-check

- fix-code-consistency, LOW, stale unqualified rule in `read`'s doc and the description's intro: fixed.
- fix-code-consistency, LOW, an unqueried read counts as a recovery: fixed.
- fix-code-correctness, LOW, an unqueried read counts as a recovery (duplicate of the above): fixed.
- fix-code-correctness, LOW, an untiled or minimized return home is not recorded: fixed differently.
  An untiled return is now recorded; a minimized window stays unread, as every minimized window does.
- fix-proposal, LOW, the fallback fires beside the entry's open window: fixed.
- fix-proposal, LOW, the newer-window row does not cover the PID check: fixed.
- fix-proposal, LOW, an unqueried read counts as a recovery (duplicate): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
