---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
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
  - id: F26
    disposition: fixed
---

## What changed

All findings are fixed.

- `5674d08a3`: F1, F2, F3, F4, F5, F6, F8, F9, F10, F11, F12, F13, F15, F16, F17, F18, F19, F21, F22, F23.
- `45efbb405`: F7.
- `b6d55fd33`: F14.
- `532e20edd`: F20.
- `4f6a513ef`: F24.
- `10143da01`: F25.
- `80c33a2e4`: F26.

Notes on the fixes:

- F3: `NewStaleEntryError` serves the removed path of `checkExpected` and both refusals of `statusWrite`.
  The changed and already-exists refusals stay in `boardengine`'s own helper.
- F5 with F20: a refusal's message shows while the poll retries, and stays beside the `lym board open` line once the bound is spent.
- F12: the cap row uses a strand name that does not parse, which takes the fallback cap whatever the config holds.
- F13: the stale edit and release tests are now one table with the promote row.
- F19: `BoardChanged` is replaced by `refreshRevision`, which reads, stores and wakes under one mutex.
- F21: the one row that needs a second probe now has a one-minute start bound.
- F22: the unreadable-anchor row breaks the beam's anchor marker from the workspace-content hook.

The commit `5674d08a3` carries two `Loosened-Check` trailers.

## Verification

- `lym gate test --tier 0 --tier 1` over `boardengine`, `boardserve`, `boardcli`, `fabricengine` and `ideengine`: tier1 passed.
  Tier0 failed on two new `boardserve` rows whose project fixture lacked a type label.
  After that fixture fix, tier0 on `./internal/boardserve` passed.
- `lym gate test --tier 0 ./cmd/lym` passed.
- The script changes in `board.html` (F1, F4, F5, F6, F15, F16, F17, F18) were not run:
  no test drives the page's script, and this machine's shell has no `node`.
  They are checked by reading only.
- F20 and F18 changed behaviour with no test of their own.

## Disputed

None.

## Deferred

None.

## Rulings

None.
