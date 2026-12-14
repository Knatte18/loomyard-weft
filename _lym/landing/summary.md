# Add static SVG sketches and a spec for an interactive hub view

Adds `docs/design/gui/`: static SVG sketches of the hub view that `docs/research/gui-contents-research.md` lists,
as the template for building it.
The sketches fix layout, hierarchy and which figures sit where, on dummy data.
`spec.md` beside them holds what a drawing cannot show: the panel frame, interaction and each panel's smallest tile.
The change is documentation only.

The pages are Now (header, attention inbox and farm), Runs, Board and Cost,
and one more sheet draws the runs, run, board and cost panels at their smallest tiles.
The report's other views, such as Beams, Sessions and Settings, have no page.

Design decisions the build would follow:

- The view is part of lym: its Go server, Go templates, htmx and SVG charts drawn in Go.
  A small amount of JavaScript or TypeScript is allowed where htmx falls short, served as plain files with no Node build.
  The report assumed no hand-written script at all.
- A page is a grid of tiled panels named in a config file, so changing a layout takes no code change.
  Each layout has its own URL, and each panel is one template and one data handler that knows nothing of the others.
- The theme is dark only.
- The board is laid out as the board README and has no filter, search or sort,
  although the report lists filters and search among what the board must hold.
- The farm panel and the header's tenting switch are not items of the report.
  The header's autonomy level is drawn as an `off` / `halts` / `full` switch that writes `beam.autonomy`,
  a write the report does not have: it shows the level as a static figure.
- The farm panel draws a per-machine throttle switch, which nothing in lym provides today.
  Building that panel means adding the control.

To check by hand:

- The `+ New` form and a board entry expanded in place are described in `spec.md` and drawn in no sketch.
- In `03-board.svg`, `board-section-sort` is first in the queue but its first and up buttons are drawn enabled,
  while `spec.md` says a button that cannot move the task is disabled.
- `03-board.svg` counts 27 board entries and the smallest-tile board in `05-small-tiles.svg` counts 26.

## Merge danger

**Door:** two-way
**Blast radius:** docs
