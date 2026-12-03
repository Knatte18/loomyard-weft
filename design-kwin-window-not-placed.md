# A window opened with placement next stays on the active desktop

`kwin-window-not-placed` · Task · bug, reed, termwindow · running · Code-Burler-Review

## Seen (2026-12-03, hand check 1 of the KDE placement)

With `desktop.window_placement: next` on the machine layer and `beam.window_placement` unset on the prime,
the orch ran `lym reed window /home/knatte/Code/loomyard-LYMHUB/broad-tests-gatecli` at 14:59 while the operator stood on desktop B2.
The worktree's home in `_bolt/.lym/window-places/places.json` is B3, where its first window already sat.
The new window opened on B2, the active desktop, and stayed there; places.json then recorded `lastDesktop` B2 with home B3.

The KWin journal (`journalctl --user -u plasma-kwin_wayland.service`) shows three `lym-kwinplace` query runs at 14:59:15 to 14:59:17,
each ending with `end {}`, and no arm script and no move.
The machine's `desktop.window_command` (`arrange-to-tiles.sh`) ran right after, as it does only for a window the placement did not move.
In the last query, B3's tile report lists its four lower tiles with no windows,
though T4, T6 and T12 have frame geometry inside them; so B3 read as having free tiles.

## Idea

Find why the placement neither armed the window for B3 before launch nor moved it after it showed,
and log the plan with its anchor and reason where the operator can read it, as the package doc says each plan is logged.
A second window of a worktree that already has one open is a case the fix covers: it should go to the home desktop too.
