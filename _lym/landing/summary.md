# Drop the Done section from the rendered README and project files

`README.md` and each `project-<slug>.md` no longer render a `Done` table, and they list no done entry.
The done rows were hard to tell apart from the open ones.
Nobody needs them there: git history keeps a landed entry, and prune removes it from the store.

## What changes

- `entrySections` in `internal/boardengine/render.go` leaves done entries out of the sections it builds, and the `Done` table is gone.
- A done project gets no row in any of these files.
  An open project under a done one still stands under the root in `README.md`.
- `list`, `get`, `find` and `prune` are untouched and keep showing done entries.

## Design decisions

- `board-data.js`, `board.html` and the browser view keep their `Done` section.
  The request names the README and the project files, and these viewers read a separate projection.
  The `Done` heading constant moves to `view.go`, its only remaining user.
- A done project still renders its own file, since an open project under it links up to that file.
- An open task or note directly in a done project is listed only in that project's file, as before.
  The `Done` row that linked to that file is gone, so `README.md` no longer leads to such an entry.
- Design files of done entries still render, since other design files link to them as dependencies.

## To check

- `TestRenderBoardData` gains a subtest over `README.md`, `project-root.md` and the file of a done project.
  It asserts that no done entry appears, that the open project under the done one stays in `README.md`,
  and that the done project's file keeps its open task.
- The line-count ratchet entry of `render.go` drops from 1066 to 1053, the file's new length.

## Merge danger

**Door:** two-way
**Blast radius:** boardengine
