# Window placement: count from the parent orch window, open in the background

`kwin-anchor-prime-window` · Task · bug, desktop, reed · running · Code-Burler-Review

## What was seen (operator, 2026-12-08)

The operator's rule: a task window counts from the desktop of its parent's window, never from the active desktop.
The parent is the orch the task runs under: the hub's orch for a root task, a beam's orch for that beam's members.
ly's orch window sits on B3, so under `next` an ly root task's window goes to B4 (or later, if B4 is full).
tenter's orch window sits on B6 under `same`, so a tenter root task's window goes to B6.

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

- A task window's anchor is its parent orch's window, found from the process tree rather than a places entry or a title:
  the parent orch's tmux session has an attached client (`tmux list-clients`, the client pid),
  the client's ancestor chain reaches the terminal process that shows it (Konsole),
  and KWin names the window of that pid and the desktop it is on.
  This works whether lym or the operator opened that window, and reads the desktop it stands on at the time.
  When no client is attached, or KWin knows no window of that pid, the window is left where it opens and the log says why;
  it never falls back to the active desktop.
- Each hub's own `window_placement` decides its windows: find why the tenter hub's window read `off` from the machine setting and not the hub's `same`.
- A window lym spawns never takes the focus (operator, 2026-12-08): the operator may be typing in another window when it opens,
  and the focus must stay there.
  The new window opens in the background on its target desktop, never activated and never raised over the window that has the focus;
  the KWin arm script that sets its desktop and output as KWin adds it can also keep it from being activated,
  for example by handing the focus back to the window that held it, or a KWin rule with focus stealing prevention for lym's windows.
- A test covers a root task under `next` and under `same` with the prime on a desktop other than the active one.
