# Window placement waits only ten seconds for an unrecorded parent

Under the `same` and `next` placement modes, a window with no home desktop is counted from its parent window's desktop.
The placement child waits for the parent's entry in the places file to settle before it plans.
When the file held no entry of the parent, the child still waited the whole 180-second parent bound and logged nothing.
That happens, for one, when the prime window was opened by hand, which no placement records,
and the file holds no entry of it from an earlier placement.
Meanwhile the window stayed where KWin opened it and its entry stayed unsettled, so it looked as if it would never be placed.
After the bound it was counted from the current desktop.
Under `off` no parent wait runs.

## What changes

- `awaitParent` gives up once ten seconds (`defaultParentAbsentWait`) have passed since the wait began
  and the places file holds no entry of the parent.
  An entry that shows up unsettled within that time is waited for up to the full parent bound, as before.
  Poll sleeps are capped at the absent bound while there is no entry, so backoff does not overshoot it.
- `awaitParent` returns why it gave up instead of a bool: no entry, the parent bound passing, or the context ending.
- `placeWindow` logs at Info when it starts waiting for the parent,
  and at Warn, with the reason, when the wait gives up.
  A cancel logs no give-up line.
- A wait that gives up moves the parent deadline to the current time.
  The placement then takes the lock and does not loop back into another wait.
  If the parent's desktop is still unknown there, the window is counted from the current desktop.
- The package doc states the shorter wait for an absent parent and that a parent wait that gives up logs why.

## Design decisions

- No overall time limit is added around the child.
  The defect is one wait that could not succeed and said nothing, so the change bounds and logs that wait.
- The absent bound equals the window wait's ten seconds.
  A placement records its window as it starts,
  so a parent window opened at about the same time as its child still has time to appear in the places file.

## Tests

- `NoParentEntryFallsBackWithinTheAbsentBound` runs under `next` with no parent entry.
  It pins the sleeps to 1s, 2s, 4s and 3s, the target to the desktop after the current one, and an empty home.
- `AnUnsettledParentIsPolledWithBackoff` takes over the backoff assertion
  of the removed `NoParentEntryFallsBackToTheCurrentDesktop`, now with an unsettled parent entry.
- `AParentRecordedLateIsWaitedForPastTheAbsentBound` covers a parent entry
  that shows up within the absent bound and settles after it.
- `TestFlow_PlaceLogsWhyItGaveUpOnTheParent` checks the waiting line, the give-up line and each give-up reason
  in the captured log, and that a cancel during the wait logs no give-up line.

## To check by hand

The tests drive the flow through a fake harness, and a live Plasma session is a separate check:
set `beam.window_placement` to `next`, open the prime window by hand, and open a task window.
Two preconditions apply:

- The places file holds no entry of the prime.
  An entry left by an earlier placement persists: a settled one ends the wait at once,
  and an unsettled one is waited for up to the full 180 seconds.
- The task window has no home desktop that still exists, or no parent wait runs.

The parent wait should give up after ten seconds,
and the task window's trace should hold both the waiting line and the give-up line.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
