# Window placement counts from the active desktop, not the prime window

`kwin-anchor-prime-window` · Task · bug, desktop, reed

## What was seen (operator, 2026-12-08)

The operator's rule: a task window counts from the desktop of its hub's prime window, never from the active desktop.
The ly prime sits on B3, so under `next` an ly task window goes to B4 (or later, if B4 is full).
The tenter prime sits on B6 under `same`, so a tenter task window goes to B6.

What happened instead:

- `lym-calls-tenter` (ly, mode `next`), 2026-12-08 12:30, log in its worktree's `.lym/logs`:
  `the parent window's place is not known before the launch, so the window counts from a stand-in`
  (`the placement of the window of "loomyard" did not finish`),
  then `gave up waiting for the parent window's place` (`the places file holds no entry of "loomyard"`),
  and `anchor=B6 anchor_from="the current desktop" target=B7`.
  The prime's window never has an entry in the hub's places file (`_bolt/.lym/window-places/places.json`),
  so every ly task window falls through the stand-ins to the active desktop, B6 at that time.
- `netconfine-budgets` (tenter hub), 12:06:43: `mode=off mode_from="desktop.window_placement on this machine"`,
  so the window stayed where it opened, though the operator has tenter on `same`.

## Idea

- A task window's anchor is its parent orch's window, the prime's for a root task:
  lym knows the prime's window (its pid, or its desktop recorded when the prime starts or is placed), so the anchor never falls back to the active desktop.
  When the prime's window truly cannot be found, the window is left where it opens and the log says why.
- Each hub's own `window_placement` decides its windows: find why the tenter hub's window read `off` from the machine setting and not the hub's `same`.
- A test covers a root task under `next` and under `same` with the prime on a desktop other than the active one.
