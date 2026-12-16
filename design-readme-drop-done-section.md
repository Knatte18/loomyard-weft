# Drop the Done section from the rendered board README

`readme-drop-done-section` · Task · enhancement, board · running · Code-Burler-Review

The board README in the Bolt checkout ends each section list with a `Done` table (`doneHeading` in internal/boardengine/render.go).
The operator finds the done rows hard to tell apart from the open ones, and does not need them:
a landed entry is found again in git history, and prune removes it from the board anyway.

Change:
- The README and each project's file render no `Done` section and no done entry.
- A done project gets no row anywhere; an open project under a done one stays under the root, as now.
- `lym board list`, `get`, `find` and `prune` keep showing done entries as they do; only the rendered files change.
- Update the docs and tests that describe or pin the `Done` section.
