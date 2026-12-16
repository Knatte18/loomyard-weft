# boardengine: drop done entries from the board README and project files

`README.md` and each `project-<slug>.md` no longer render a `Done` table.
Done rows are hard to tell apart from open ones,
and a landed entry can be found in git history, while prune removes it from the board anyway.

- A done entry is listed in no markdown board file, and a done project gets no row in any of them.
- An open project under a done one still stands under the root.
- `lym board list`, `get`, `find` and `prune` treat done entries as before.

## Design decisions

- `board-data.js` and `board.html` keep the done entries under their `Done` section until a prune,
  so `doneHeading` moves from `render.go` to `view.go`.
  Only the markdown board files drop them.
- A done project's `project-<slug>.md` is still rendered, without its done entries.
  `README.md` loses the link its `Done` row held,
  so an open task or note left in a done project is no longer reachable that way.
  It is still listed in the project's own file.
  That file can still be linked from an open sub-project's file,
  and from a "parked by" line, in `README.md` too, when the done project is parked.

## Merge danger

**Door:** two-way
**Blast radius:** board
