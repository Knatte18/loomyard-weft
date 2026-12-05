# kwinplace: arm the desktop before launch when the parent has no place

A run's terminal window could still open on the active virtual desktop and move afterwards, or never move.
`internal/kwinplace` plans the desktop before the launch and loads a script that sets it as KWin adds the window.
That path was skipped whenever the window counted from a parent whose place was not yet in the places file:
`ArmDesktop` returned without arming, and the window was placed only once it showed.
A failed pre-launch query and a script that never saw its window left no clear trace in the log either.

## What changes

- A window that counts from its parent now waits before the launch for the parent's place.
  The wait is bounded by 3 seconds, by 1 second when the parent has no entry in the places file at all,
  and by the time left in the launch's own deadline, so it never holds the launch back past the arm budget.
- KWin is queried again after that wait, whether the place settled or the wait gave up, since the parent's window may have shown or moved meanwhile.
  The re-query is bounded by 1 second.
  When it fails while the launch's deadline holds, the plan reads the snapshot from before the wait and logs a warning.
- When the parent's place is still unknown, the window counts from the stand-in anchor the placement after the launch falls back to,
  and the plan carries that anchor's counted and fallback state.
  The window is armed for that desktop instead of opening unplaced.
- These pre-launch failures now name their cause:
  the first query's error is wrapped as a query before the launch,
  a wait that gives up or has no time left logs the reason,
  and the planning log line carries the anchor desktop beside where it came from.
  The error of the script load itself is returned as before.
- A script armed before the launch that is still loaded when it is disarmed has not moved its window.
  `Runner.Disarm` now reads `isScriptLoaded` twice, one poll apart, so a script unloading itself can finish,
  and returns `ErrScriptMissedWindow` when the script is still loaded, joined with the unload's own error if that failed.
  The placement after the launch logs a warning for it.
  The disarm of a script armed for a window that never launched treats it as expected and stays quiet.

The placement after the launch still plans again under the placement lock and moves the window should the armed desktop differ.
Only the pre-launch plan changes.

## Design decisions

- The wait reuses the placement's own parent wait with tighter bounds, so the pre-launch and post-launch paths agree on what "settled" means.
- A parent with no entry in the places file gets the short bound, since a parent never placed never gets an entry.
  Waiting the full 3 seconds there would delay the launch for nothing.
- A stand-in anchor was chosen over arming nothing:
  a possibly imperfect desktop from the start is better than the active desktop, and the placement after the launch corrects a wrong guess.
- The stale-script check polls twice because a script that has moved its window unloads itself a moment later.
  A single read would report a false miss.
  An error from the read counts as "not loaded", so a KWin hiccup never produces the warning.

## To check by hand

Not run against a live KWin session:

- Launch a run window whose parent has no entry in the places file yet, with the active desktop not the target.
  The window should open on its target desktop and never show on the active one.
- Look for the new log lines when the wait gives up, when the re-query fails and when a script is disarmed while still loaded.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
