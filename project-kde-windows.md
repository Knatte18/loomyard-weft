# P1 KDE windows: lym windows open on their desktop and tile predictably

Rendered 2026-12-03 11:10 UTC; every age below is as of then.
Under: [Board](README.md).

`kde-windows` · Age 3h · Lane `fast` · Owner `neve`

Window placement on KDE Plasma: open straight on the target desktop, and a clear tiling rule

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **KDE windows open on their target desktop and fill its existing tiling**<br>• Set the desktop at windowAdded, and fill the per-desktop KWin tiling the operator sets instead of building grids | [`kwin-open-on-home-desktop`](design-kwin-open-on-home-desktop.md) | darn | Code-Burler-Review | neve | `A [1]` | 3h<br>37m | desktop, termwindow |
