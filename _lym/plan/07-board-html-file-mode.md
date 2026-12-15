# Card 7 — board-html-file-mode

**Edit:**
- `internal/boardengine/board.html`
- `internal/boardengine/view.go`
- `internal/runproc#RoleBoardServer`
- `internal/runproc/doc.go`

**Uses:**
- `internal/boardengine/doc.go`
- `internal/boardengine_test#TestViewerPage`
- `internal/boardengine_test#TestRenderToDisk_ShowsTheAccounts`

**After:**
- `6-retire-board-server`

**Intent:** Cut `board.html` down to the file mode `render.go` writes, and mark `runproc`'s board server role as an older binary's.

`board.html` keeps the page over `window.BOARD`: header, filters, search, project tree, sections, entry heads, details, markdown and file links.
It loses what only a served page ran:
the route and token constants, the `live` switch, the poll, the requests, the create and edit forms, the action buttons,
the stale and removed panels, and the styles and state only they used.
The header's mode word goes, and `fileHref` gives the relative link alone.
The error for a missing or broken `board-data.js` stays.
In `view.go` only the file's header comment changes: it names the hub view's Board panel in place of the viewer server, and `BoardRevision` no more.

`RoleBoardServer` keeps its value and stays out of `subjectPassSpared`.
Its comment says that only an older lym's board server registers it, and that a record of one is still ended and pruned, as `RoleAdopt`'s does for its own.
`doc.go` says the same where it lists the hub's roles.
`TestEndSubject_EndsTheRunsThenTheSubjectAndItsDobbyLast`'s row for the role in `end_test.go` stands unchanged, so the ending of a left-over record stays tested.

No test is added: `TestViewerPage` holds that each render writes the page, that it loads `board-data.js` by script tag and that it names no outside address,
and the accounts test holds that it shows `entry.account`.

**ImpactSummary:** The file-mode page looks the same; the `view.go` and `runproc` changes are comments alone.
