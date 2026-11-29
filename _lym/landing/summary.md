# A window whose parent window is unrecorded is placed within ten seconds

Under the `same` and `next` placement modes, a task window that has no home desktop is counted from its parent window's desktop.
The placement child waits for the parent's entry in the places file to settle before it plans.
When the places file held no entry of the parent, the child still waited the whole 180-second parent bound.
That happens when the parent is a prime window opened by hand, which no placement ever records.
It logged nothing while it waited.
The window stayed on the desktop where KWin opened it for three minutes, and the entry kept `settledBy: 0` all that time.
After the bound it was counted from the current desktop.

The trace of the reported window shows this.
Its child started at 11:16:32 and wrote its first trace line at 11:19:33, after the 180-second bound.
At that point its entry settled with no home, and the places file held no entry of the prime.
Under `off` no parent wait runs, which is why windows opened under `off` settled at once.

## What changes

- `awaitParent` gives up after `defaultParentAbsentWait`, ten seconds, while the places file holds no entry of the parent.
  This bound is counted from the start of the wait.
  An entry that shows up unsettled within those ten seconds is waited for up to the full parent bound, as before.
  The poll sleeps are capped so the wait ends at the absent bound, not at the next backoff step.
- `awaitParent` returns why it gave up: no entry within the absent bound, the parent bound passing, or the context ending.
- `placeWindow` logs at Info when it starts waiting for the parent.
  This puts a line in the child's own trace during the wait.
  It logs at Warn, with the reason, when the wait gives up.
  A wait that gives up moves the parent deadline to the current time.
  The placement then anchors on the current desktop under the lock and does not loop back into another wait.
- The package doc states the shorter bound for an absent parent and that a parent wait that gives up logs why.

## Design decisions

- No overall time limit is added around the child.
  Each of its waits already has its own limit: the window, the parent, the placement lock and the script lock.
  The reported child did finish, after the parent bound.
  The defect was a wait that could not succeed and logged nothing, so the fix targets that wait.
- Ten seconds matches the window wait.
  It still covers a parent and a child window opened together, where the child's placement may record its window before the parent's does.

## Tests

- `NoParentEntryFallsBackWithinTheAbsentBound` runs under `next` with no parent entry.
  It pins the sleeps to 1s, 2s, 4s and 3s, ending at ten seconds, and the target to the desktop after the current one.
  On the merge base this test waits 180 seconds and fails.
- `AnUnsettledParentIsPolledWithBackoff` takes over the backoff assertion of the removed `NoParentEntryFallsBackToTheCurrentDesktop`, now with an unsettled parent entry.
- `AParentRecordedLateIsWaitedForPastTheAbsentBound` covers a parent entry that shows up within the absent bound and settles after it.
- `TestFlow_PlaceLogsWhyItGaveUpOnTheParent` checks the waiting line, the give-up line and each reason in the captured log.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
