# Sketch the hub view as static SVGs with the operator

`gui-sketches` · Task · feature, board, docs · starting · Worktree-Create

## Aim

Draw static SVG sketches of the hub view that `docs/research/gui-contents-research.md` lists, together with the operator, one view at a time.
The sketches are the template for the later build: layout, hierarchy, and which figures sit where.

## How

- One SVG per view of the report, starting with its must items: header, attention inbox, runs in flight with run detail, board, cost.
- Dummy data that looks like a real hub's, never read from a live hub.
- The operator opens each SVG in a browser or VS Code and says what to change; the agent draws it again.
- Interaction the SVG cannot show, such as filters, drill-downs and writes, goes as short notes in a spec beside the sketches.

The stack is decided and shapes what the sketches may assume:
the view is part of lym, served by lym's Go server, with Go templates, htmx and SVG charts drawn in Go.
Go comes first; a small amount of JavaScript or TypeScript is allowed where htmx falls short,
such as dragging or resizing tiles, served as plain files with no Node build step (operator, 2026-12-13).

## A tiling view of panels

The operator wants the view easy to change, both its layout and what it holds (2026-12-13).
The sketches draw it as tiles of panels, and the spec states this frame for the build that follows:

- The layout is a config file, such as a `lym config` module: a grid naming which panel sits in which tile and how large it is.
  Changing the layout edits that file, never code.
- Each panel is one Go template and one data handler, and knows nothing of the others.
  A new panel is one template and one handler; the farm state with its throttle toggle is one such panel.
- No build step: the server reads the layout and the templates from disk in a development mode,
  and the page reloads when either changes, so a sampler session can change the view live while the operator watches.
- The sketches draw each panel so it works at more than one tile size, and the spec names each panel's smallest size.

## Lands

The SVGs and the spec under `docs/design/gui/`. No code.
