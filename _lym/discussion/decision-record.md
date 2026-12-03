## Goal

```markdown
## Seen (2026-12-03)

A Konsole window lym opens appears on the active virtual desktop first and is then moved to its target desktop.
`internal/kwinplace` places a window only after it shows:
`Flow.awaitWindow` (`flow.go`) polls KWin until the window appears, then waits for the parent's place, plans the desktop and runs `apply.js`.

`internal/kwinplace` also builds each desktop's grid itself: as many zones as lym windows on the desktop, over the fewest rows,
and `apply.js`'s `buildGrid` tears down the desktop's tiles and splits its root tile anew at every placement.
So every new window resizes the others, and the layout the operator set on a desktop is lost.
The operator found the tiling a mess.

## Operator decision (2026-12-03)

- lym never builds, splits or changes a desktop's tiling.
  The operator sets each desktop's tiling in KWin, and it varies per desktop: desktop B3 holds 2×4 now.
- lym puts a window into a free tile of the layout that stands on its target desktop, and keeps to that layout.
- When the desktop's tiles are full, lym goes to the next desktop and uses the tiling that stands there.
- Every desktop has a tiling: a desktop whose root tile is not split is a 1×1 tiling and takes one window.
- lym never creates a desktop; the operator keeps the desktops the machine has.
  When every desktop from the target on is full and no next desktop exists, the window goes onto the last full desktop untiled,
  so the operator sees that the desktops are full and changes a tiling.
- A window that closes leaves its tile free for the next window, and no window moves to fill it.

## Work

Open the window straight on its target desktop:

- Plan the target desktop before the launch, from the places file, the parent's place and each desktop's free tiles,
  as far as they are known then.
- Load a short KWin script before the launch that listens on `workspace.windowAdded`,
  matches the new window by its pid or its unique title,
  sets its `desktops` (and output) at once, and unloads itself.
  KWin emits `windowAdded` when it manages the window, before its first frame shows, so the window is never seen on the active desktop.
- The snap into a tile stays in the flow after the window shows; only the desktop choice moves before the launch.
- When the target cannot be planned before the launch, such as a parent with no place yet, the window is placed after it shows as now.

Fill the tiling that stands:

- `apply.js` snaps windows into the leaves of `workspace.rootTile(output, desktop)` as they are, with no `buildGrid`;
  `query.js` already reads each desktop's leaves.
- A desktop's capacity is its leaf count; the planner stops sizing grids, and the minimum tile size goes.
- The spill to later desktops, the retile and the watch's regrid follow the same rule, and the code that creates desktops goes.
- `docs/` describes the new rule.

## Open point

- Whether `windowAdded` comes early enough on Plasma 6 Wayland for no frame to show on the active desktop; a short hands-on check answers it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - close-watch-moves-windows-into-freed-tile (class scope, severity MEDIUM, open in rounds 1)
  - mode-next-from-last-desktop-untiled-beside-free-tiles (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
