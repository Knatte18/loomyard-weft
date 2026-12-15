# Card 3 — board-panel

**Create:**
- `plan:internal/hubview#boardPanelName` -> `const boardPanelName = "board"`
- `plan:internal/hubview#boardOpenParam` -> `const boardOpenParam = "board-open"`
- `plan:internal/hubview#boardFoldParam` -> `const boardFoldParam = "board-fold"`
- `plan:internal/hubview#boardPanel` -> `type boardPanel struct`
- `plan:internal/hubview#boardPanel.Smallest` -> `func (boardPanel) Smallest() Size`
- `plan:internal/hubview#boardPanel.Render` -> `func (boardPanel) Render(w io.Writer, request PanelRequest) error`
- `plan:internal/hubview#boardPage` -> `type boardPage struct`
- `plan:internal/hubview#boardProject` -> `type boardProject struct`
- `plan:internal/hubview#boardSection` -> `type boardSection struct`
- `plan:internal/hubview#boardRow` -> `type boardRow struct`
- `plan:internal/hubview#boardProjects` -> `func boardProjects(request PanelRequest, view boardengine.BoardView, compact bool) ([]boardProject, error)`
- `plan:internal/hubview#panelLink` -> `type panelLink struct`
- `plan:internal/hubview#linkPanel` -> `func linkPanel(request PanelRequest, name string, set map[string]string) panelLink`
- `plan:internal/hubview#toggled` -> `func toggled(list, value string) string`
- `plan:internal/hubview#boardFileURL` -> `func boardFileURL(shortname, name string) string`
- `plan:internal/hubview#namesFile` -> `func namesFile(view boardengine.BoardView, name string) bool`
- `plan:internal/hubview#Server.serveBoardFile` -> `func (s *Server) serveBoardFile(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#Hub.board` -> `func (h Hub) board() (*boardengine.Board, boardengine.BoardView, error)`
- `plan:internal/viewcli#boardOf` -> `func boardOf(prime *lymcwd.Location) func() (*boardengine.Board, error)`
- `internal/hubview/templates/board.html`
- `internal/hubview/board_test.go`

**Edit:**
- `internal/hubview#Hub`
- `internal/hubview#panels`
- `internal/hubview#NewServer`
- `internal/hubview#TestValidateLayouts`
- `internal/hubview/static/view.js`
- `internal/viewcli#listHubs`
- `internal/viewcli#readHub`
- `internal/viewconfig/template.yaml`
- `docs/hub-view.md`
- `pattern/PATTERN-cli-cobra.md`

**Extends:**
- `internal/hubview/doc.go`
- `internal/viewcli/doc.go`
- `internal/hubview/static/view.css`
- `docs/reference/claude-accounts.md`

**Uses:**
- `internal/boardengine#Board.View`
- `internal/boardengine#FormatAge`
- `internal/boardengine#IsRunStatus`
- `internal/fabriclayout#BoardDir`
- `internal/hubview#renderMarkdown`
- `internal/hubview#filterURL`
- `internal/hubview#runsPageURL`
- `internal/hubview#hasRunsLayout`
- `internal/hubview#recordPage`
- `internal/hubview#parseStamp`

**After:**
- `1-board-view-fields`
- `2-hub-board-config`

**Intent:** Add the `board` panel, read-only in this card, and ship the Board layout that holds it.

**Reading the board.**
`Hub` gains `OpenBoard func() (*boardengine.Board, error)`, nil for a hub whose board is not read.
`Hub.board` opens it and reads its view, and for a nil `OpenBoard` it returns an error saying that this hub's board is not read here.
`viewcli`'s `boardOf` builds it from `hubboard.Config(prime)` and `boardengine.New`, with no strand name, so every write is the operator's.
`listHubs` and `readHub` set it beside the other readers.
A board that does not read shows its error in the panel, as the run list shows its own.

**Layout of the panel.**
Open projects come in README order, each under the project it stands in, and the root's own entries last.
A heading holds the handle and title, the count of open members, the design file link, a beam mark, lane, age, owner and park,
and the brief under it.
Under a heading stands one table per occupied section, in `BoardView.Sections` order, with that section's columns:

| Section | Columns |
|---|---|
| Running | handle, task, labels, slug, recipe and profile, at, owner, account, age and revised |
| Ready, Layer, Independent, Draft | handle, task, labels, slug, recipe and profile, after, queue, age and revised |
| note sections | handle, priority, note, labels, slug, after, age and revised |
| Done | handle, entry, slug, age and revised |

A done project is a row of the Done section of the project it stands under.
A title leads with `draft` or `parked` as tags; a parked entry is greyed, with its reason or the parking project under the title.
A note's brief is a bullet under its title, and its priority the letter `H` or `L`.
The slug links to the design file and `Sketch` to the decision record.
A running task's row cell links to its run through `runsPageURL` where `hasRunsLayout` holds.
A tile narrower than the grid or lower than six rows leaves out labels, recipe, owner, account, age and briefs.
`Smallest` is 6×4.

**Folding and expanding.**
`board-fold` holds the slugs of the folded projects and `board-open` those of the expanded entries, comma-separated; `toggled` adds or removes one.
An expanded entry shows its brief, facts, file links and body, the body through `renderMarkdown`.
These links swap the panel alone, so its scroll place stays:
`linkPanel` returns the page URL from `filterURL` and the panel's own URL with the tile's size,
and the template uses them as `href` and `hx-push-url`, and as `hx-get` with `hx-target="closest .panel"`.

The panel's section refreshes from the URL the frame was drawn with, which would undo a fold.
So `view.js` gains an `htmx:configRequest` listener:
for a request a `.panel` element itself makes, it keeps `l`, `w` and `h` of the path and takes every other parameter from `location.search`.

**Files.**
`GET /h/{shortname}/b/{file}` renders one design file or decision record through `record.html`.
`namesFile`, carried over from the board server, admits only a name the current view lists, so the URL reaches no other file.
The file is read from `fabriclayout.BoardDir(hub.Path)`.
Any other name answers 404 and names the Board layout.

**Layout and docs.**
`template.yaml` gains the layout `Board`, one `board` tile of 12×11 at 0,0.
A hub with a `view.yaml` of its own keeps its own list, as `ConfigOpenMaps` says.
`docs/hub-view.md` gets the URL, the layout and the panel's row and passage.
`claude-accounts.md` names the Board panel among the views that show a running task's account.
`PATTERN-cli-cobra.md`'s bullet on `viewcli` gains `hubboard`.

**Tests.**
`board_test.go` is `tier0`, in package `hubview`, over a real board in a temp hub directory with `SkipGit`.
`TestBoardPanel` covers, as rows over one fixture:
project order with the root last and a nested project under its parent;
each section's own columns; tags, park reason and priority letter; a run link; the compact tile's dropped columns;
a fold and an expansion from the query, with the body's raw HTML dropped;
and the file route's 200 for a listed design file and 404 for `board.json`.
`TestValidateLayouts` expects the segment `board` and the panel name in its list.
The test adds about 0.3 seconds to a `tier0` run.

**ImpactSummary:** A new panel, route and shipped layout; the `view.js` listener touches every panel's refresh, whose query already equals the page's, so the others load as before.
