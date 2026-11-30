## Batch 01-board-view-projection, attempt 1

The viewer page was never run: there is no JavaScript runtime on this machine (no node), so review must read internal/boardengine/board.html.
What the page assumes of the server:
- the token arrives in the URL fragment as `#<token>`; a leading `t=` is stripped;
- the page has an inline <script> and <style> and sets innerHTML for bodies, so the CSP must allow the inline script and style;
- every answer, refusals included, is JSON with a boolean `ok`; anything else is retried as a failed request;
- a write refusal is read as stale only when the answer HAS an `entry` key (`null` for a removed entry), so other refusals must omit it;
- `fields` keys are kind (create only), title, labels (array), brief, body, project (slug, "" for the root), depends_on (array of slugs, tasks only);
  edit sends only the fields the operator changed, create sends `slug` at top level and no `revision`.
The view carries only unmet dependencies, so the page's edit form prefills depends_on with those; a changed list drops the already met ones.
boardengine.StaleEntryError.Fresh is nil for a removed entry and also for a project, so nil alone does not mean removed.
boardengine.EntryRevision returns (string, error).
Gate calls here leave comment-lint fixes made by a cold fixer in the tree; re-read changed files before editing them.

Reads:
- `internal/boardengine/view.go`: BoardView, ViewProject, ViewEntry and their JSON keys, EntryRevision, BoardRevision, Board.View, buildView
- `internal/boardengine/expected.go`: Board.Expecting, StaleEntryError and the check run under the write lock
- `internal/boardengine/board.go` lines 17-215: Board, New, boardCriticalSection, migrateLoaded, UpsertTask, SetStatus
- `internal/boardengine/board.html`: the viewer page, its route constants, request and write bodies
- `internal/boardengine/project_test.go` lines 19-45: newProjectBoard and seedBoardJSON test helpers
