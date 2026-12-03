# P1 KDE windows: lym windows open on their desktop and tile predictably

Rendered 2026-12-03 08:12 UTC; every age below is as of then.
Under: [Board](README.md).

`kde-windows` · Age 2m · Lane `fast` · Owner `neve`

Window placement on KDE Plasma: open straight on the target desktop, and a clear tiling rule

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Open a lym window straight on its target KDE desktop**<br>• Set the desktop at windowAdded instead of moving the window after it shows on the active desktop | [`kwin-open-on-home-desktop`](design-kwin-open-on-home-desktop.md) | darn | Darn-Write | neve | `B [2]` | 4m<br>2m | desktop, termwindow |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E5 |  | **Fill the tiling each desktop already has; never build a grid**<br>• lym keeps to the per-desktop KWin tiling the operator sets and moves on to the next desktop when it is full | [`kwin-use-desktop-tiling`](design-kwin-use-desktop-tiling.md) | T3 |  | 0m<br>0m | desktop, termwindow |
