# Bring the repository README up to date and add a module layering figure

`readme-refresh-module-layers` · Task · enhancement, docs

## Seen (operator, 2026-11-29)

The repository's `README.md` has fallen behind what lym does today.
LoomYard has many modules now, and no figure shows how they layer.

## Change

- Rewrite the stale parts of `README.md` against the code and `docs/overview.md` as they stand on main:
  what lym is, its recipes, its main verbs and how a run goes from the board to a landing.
  Keep it an entry point that links to `docs/` for depth, not a second overview.
- Add a large rendered figure of the module architecture in layers: the `internal/` packages grouped into layers,
  from the CLI and engines at the top to the shared plumbing at the bottom, with the dependency direction between layers.
  Derive the layers from the real import graph (`go list -deps` or the import lines), not from memory,
  and name any import that goes against the layering in the run's report.
- Render the figure so GitHub shows it in the README: a checked-in SVG, or Mermaid when it stays readable at this size.
  Keep the source the figure is made from beside it, so it can be redrawn when modules change.

## Bounds

Docs only: no change to Go code.
