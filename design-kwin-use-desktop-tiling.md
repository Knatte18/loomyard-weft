# Fill the tiling each desktop already has; never build a grid

`kwin-use-desktop-tiling` · Note · enhancement, desktop, termwindow

Depends on: [`kwin-open-on-home-desktop`](design-kwin-open-on-home-desktop.md)

## Seen (2026-12-03)

`internal/kwinplace` builds each desktop's grid itself: as many zones as lym windows on the desktop, over the fewest rows,
and `apply.js`'s `buildGrid` tears down the desktop's tiles and splits its root tile anew at every placement.
So every new window resizes the others, and the layout the operator set on a desktop is lost.
The operator found the tiling a mess.

## Operator decision (2026-12-03)

- lym never builds, splits or changes a desktop's tiling.
  The operator sets each desktop's tiling in KWin, and it varies per desktop: desktop B3 holds 2×4 now.
- lym puts a window into a free tile of the layout that stands on its target desktop, and keeps to that layout.
- When the desktop's tiles are full, lym goes to the next desktop and uses the tiling that stands there.
- Every desktop has a tiling: a desktop whose root tile is not split is a 1×1 tiling and takes one window.

## Work

- `apply.js` snaps windows into the leaves of `workspace.rootTile(output, desktop)` as they are, with no `buildGrid`;
  `query.js` already reads each desktop's leaves.
- A desktop's capacity is its leaf count; the planner stops sizing grids, and the minimum tile size goes.
- The spill to later desktops, the retile and the watch's regrid follow the same rule.
- `docs/` describes the new rule.

## Open points

- A next desktop that does not exist: create it (it then has no tiling), or stop and leave the window where it opens.
- A window that closes: its tile stays free for the next window, and no window moves to fill it.
