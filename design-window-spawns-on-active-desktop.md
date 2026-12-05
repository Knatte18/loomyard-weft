# A run window still opens on the active desktop and only later moves, if at all, to its own desktop and tile

`window-spawns-on-active-desktop` · Task · bug, termwindow · running · Code-Burler-Review

## Seen (operator, 2026-12-05)

A run's terminal window opens on the active virtual desktop, and only afterwards is it sometimes moved to the desktop and KWin tile it belongs on; sometimes it stays.
`internal/kwinplace` says the desktop is chosen before launch and an arm script on KWin's `windowAdded` sets the desktop as KWin adds the window, so it never shows on the active desktop first.
That does not hold on the operator's machine.

## Idea

Find why the pre-launch path does not take: the arm script missing the window (title match, timing, the script lock), a plan that falls back to moving after the window shows (parent with no place yet, failed plan), or the pre-launch checks failing so the window opens unplaced.
The window must open on its target desktop from the start, every time; when the arm fails, the run's log names why.