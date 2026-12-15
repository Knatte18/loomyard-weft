# Card 4 — board-writes

**Create:**
- `plan:internal/hubview#boardFormParam` -> `const boardFormParam = "board-form"`
- `plan:internal/hubview#maxBoardFormBytes` -> `const maxBoardFormBytes = 1 << 20`
- `plan:internal/hubview#boardWrite` -> `type boardWrite struct`
- `plan:internal/hubview#boardAnswer` -> `type boardAnswer struct`
- `plan:internal/hubview#boardForm` -> `type boardForm struct`
- `plan:internal/hubview#staleView` -> `type staleView struct`
- `plan:internal/hubview#staleView.Error` -> `func (e *staleView) Error() string`
- `plan:internal/hubview#staleEntry` -> `func staleEntry(err error) (*boardengine.ViewEntry, bool)`
- `plan:internal/hubview#entryOf` -> `func entryOf(view boardengine.BoardView, slug string) (boardengine.ViewEntry, bool)`
- `plan:internal/hubview#joinWarnings` -> `func joinWarnings(warnings ...string) string`
- `plan:internal/hubview#readBoardWrite` -> `func readBoardWrite(op string, form url.Values) (boardWrite, error)`
- `plan:internal/hubview#applyBoardWrite` -> `func applyBoardWrite(board *boardengine.Board, write boardWrite) (warning string, err error)`
- `plan:internal/hubview#upsertFields` -> `func upsertFields(view boardengine.BoardView, write boardWrite) (map[string]any, error)`
- `plan:internal/hubview#promoteNote` -> `func promoteNote(board, expecting *boardengine.Board, view boardengine.BoardView, write boardWrite) (string, error)`
- `plan:internal/hubview#setTaskStatus` -> `func setTaskStatus(expecting *boardengine.Board, view boardengine.BoardView, write boardWrite) (string, error)`
- `plan:internal/hubview#queuePlaceOf` -> `func queuePlaceOf(form url.Values) (boardengine.QueuePlace, error)`
- `plan:internal/hubview#openingDigest` -> `func openingDigest(value string) string`
- `plan:internal/hubview#boardFormOf` -> `func boardFormOf(request PanelRequest, view boardengine.BoardView) *boardForm`
- `plan:internal/hubview#queuePeers` -> `func queuePeers(view boardengine.BoardView, entry boardengine.ViewEntry) []boardengine.ViewEntry`
- `plan:internal/hubview#Server.panelRequest` -> `func (s *Server) panelRequest(hub Hub, hubs []Hub, query url.Values) PanelRequest`
- `plan:internal/hubview#Server.serveBoardWrite` -> `func (s *Server) serveBoardWrite(w http.ResponseWriter, r *http.Request)`
- `internal/hubview/boardwrite_test.go`
- `internal/viewcli/boardwrites_linux_integration_test.go`

**Edit:**
- `internal/hubview#NewServer`
- `internal/hubview#Server`
- `internal/hubview#PanelRequest`
- `internal/hubview#Server.servePanel`
- `internal/hubview#boardPanel.Render`
- `internal/hubview#boardPage`
- `internal/hubview#boardRow`
- `internal/hubview#boardProjects`
- `internal/hubview/templates/board.html`
- `internal/hubview/static/view.js`
- `internal/hubview/static/view.css`
- `internal/hubview/doc.go`
- `docs/hub-view.md`

**Uses:**
- `internal/boardengine#Board.Expecting`
- `internal/boardengine#StaleEntryError`
- `internal/boardengine#Board.UpsertTaskReporting`
- `internal/boardengine#Board.SetStatusReleasingProject`
- `internal/boardengine#Board.PromoteTo`
- `internal/boardengine#Board.MoveInQueue`
- `internal/boardengine#Board.DecisionRecord`
- `internal/boardengine#MaxSlugLength`
- `internal/hubview#lifecycle.begin`
- `internal/hubview#lifecycle.check`
- `internal/hubview#refusalStatus`
- `internal/viewcli#startBuiltServer`
- `internal/viewcli#postAction`

**After:**
- `3-board-panel`

**Intent:** Let the Board panel write the board in the server's own process, with every write the board server had and four more.

**The route.**
`POST /h/{shortname}/board/{op}` takes a form.
Its query is the panel's own: `l`, `w`, `h` and the page's parameters, so the answer is the panel drawn anew.
`Server.panelRequest` is the part of `servePanel` that reads that query, shared by both, and `servePanel` keeps its size check.
A form over `maxBoardFormBytes` answers 422 naming the cap and asking for a shorter text, since the frame swaps no 413.
Its `HX-Retarget` and `HX-Reswap` headers put the line in the open form's message place, so the form stands as typed.

| Op | Board call | Form |
|---|---|---|
| `create` | `UpsertTaskReporting` | kind, type, title, slug, project, brief; labels, body, depends_on |
| `edit` | `UpsertTaskReporting` | any of title, brief, body, labels, type, project, depends_on, and priority for a note |
| `release`, `draft` | `SetStatusReleasingProject` | none |
| `promote` | `PromoteTo` | none |
| `queue` | `MoveInQueue` | `place` of `first`, `last`, `before` or `after`, with `anchor` for the last two |
| `park` | `UpsertTaskReporting` | `reason`, which sets `parked`, or `parking`, a parked project, which sets `project` |
| `unpark` | `UpsertTaskReporting` | none; sets `parked` empty |
| `priority` | `UpsertTaskReporting` | `priority`, judged by the board |

Every op but `create` carries `slug` and `revision`, and each call runs on `board.Expecting(slug, revision)`.
The board then checks the revision under its write lock, and its own rules all run: run lock, labels, parks, task creation.
The board server's `undraft` is `release` on a draft: both call `SetStatusReleasingProject` with a nil status.
So `release` carries it and no op of that name stands.

**Rules carried over.**
`staleView`, `staleEntry`, `entryOf`, `joinWarnings`, the request check, the promote and the status rule come from `internal/boardserve/write.go` with their messages.
Each message that names the page's JSON fields names the form's instead.
A release of a task a run holds, a status write on a note, a draft of a task with a status, and a promote of a task stay refused.
A project is no view entry and the panel offers no write on one, so its status rule is not carried over.
A missing revision, or one on a create, stays refused.
`release` takes a draft or a hand-set status, as before, and on a released task it answers that nothing is to be released.

`upsertFields` sends only the fields the operator changed since the form was opened, as the old page did, and refuses an edit that changes none.
Beside each field the form posts `was-<field>`, the `openingDigest` of the value the field opened with, and a field whose digest still matches is not sent.
The view's current value is never the baseline: after a stale refusal it holds another session's change, and an untouched field would revert it.
`\r\n` becomes `\n` before the digest and before the write, since a browser posts a text area so, and that would otherwise change every body.
A field absent from the form is not sent, and a present empty one clears it; each label form posts an empty `labels` value first.
`type` swaps the type label and keeps the other labels, read from the view the revision is checked against.
`park` with both fields, with neither, or with a project that is not parked is refused, naming the two ways.

**Answers.**
- A write that landed answers 200 with the panel, the form closed, the entry expanded for a `create` and marked as just written.
  `HX-Push-Url` carries the page URL that fits.
  A warning shows above the projects.
- A stale refusal answers 409 with the fresh entry beside the operator's edit.
  The form takes the fresh revision and offers `save over it` and `drop my edit`.
  A field the operator changed keeps the posted text and its opening digest;
  an untouched one takes the fresh entry's value and digest, so `save over it` sends the operator's own changes alone.
  An entry that was removed shows the posted text with no save.
  A stale button with no text, such as `Release`, shows the refusal and the entry as it stands.
- A `create` whose slug a task or note holds is also a `StaleEntryError`, and answers 409 in a form of its own.
  The form stays a create with the posted text, an editable slug and no revision, asks for another slug,
  and links to the existing entry's edit form; it offers no `save over it`, which would overwrite an unrelated entry.
- Any other refusal answers 422.
  A refused form shows the posted text with the refusal over it, and a refused button shows the refusal on its entry's row, marked `data-hold`.
- A board that cannot be read before the write answers 422 with nothing written.
  The panel then shows the cause and the posted form alone, drawn from the posted values without a view and marked `data-draft`,
  with its button to send it again.
- A board that cannot be read after a landed write answers 200 saying that it landed and why the board does not show.
  `serveBoardWrite` opens the board once for the write and anew for the answer.

**The action hold.**
Each write runs between `s.life.begin` and its `end`, so no restart, idle exit or stop cuts it.
`begin` refuses while the server closes, which answers 409 with the text kept in the form.
The key holds a counter on `Server`, so two writes never refuse each other; the board's write lock orders them.
A write's note reads `board <op> of <slug>, which ends by itself`,
since `begin`'s refusal tells the reader to end the actions it lists and a board write has neither an end action nor a process.

**The forms.**
One form is open at a time, named by `board-form`: `new`, or `<kind>:<slug>` with the kinds
`edit`, `labels`, `type`, `project`, `after`, `park`, `queue` and `priority`.
A `<kind>` form shows its own fields and posts to the op of the table, `edit` for the first five.
`+ New` opens the short form with note chosen; labels, body and `depends_on` sit in a `details`.
Labels are checkbox chips with a cross, plus a field with a `datalist` of the configured labels.
A row ends with its next step, the first of these that fits: `Unpark` on an entry parked itself,
`Release` on a draft or hand-set status, `Draft` on a released task, `Promote` on a note.
Then comes the `⋯` menu with the rest that fit its kind and status, and `Copy slug`.
While a task stands under its project's park, `Release` is disabled with that project as its tooltip, since the board refuses it.
In dev mode the panel draws no write control, since the server's 403 would replace the panel and the typed text.
A task a run holds offers `Edit…`, `Labels…` and `Copy slug` alone, and a done entry `Copy slug` alone.
A released task that is no front task has the four queue buttons and `Queue before…`.
`queuePeers` lists the tasks of its queue, same `ParentBeam`, no front task, by `Queue`.
`up` posts `before` the one ahead and `down` posts `after` the one behind, and a button that cannot move is disabled.

**`view.js`.**
- `holdsDraft` compares a field with its default value, default selection or default check, not with empty,
  since an edit form opens filled in, and takes a form to leave out.
  A form marked `data-draft`, which the 409 and 422 answers draw, always counts.
- A refresh of a `.panel` is held while it holds a draft, a message marked `data-hold`, an open `⋯` menu or a focused field.
  Each message has a dismiss link.
  Only a request the panel itself makes is held, so the answer to a form always swaps.
- A request whose target is or holds a panel asks to confirm first while a form in it, other than the one sent, holds a draft.
  That covers the other panels' filter links, which swap the whole page.
- The slug field follows the title, lower-cased with `-` for every other run of characters and cut at the field's `maxlength`, until it is edited.
- `Copy slug` writes to the clipboard.

**What this lets through, and its bound.**
A holder of the server's token can now change any board entry as the operator, creating tasks and releasing them included.
The bound is that of the board server it takes over from:
the token cookie, the Host check, and the Origin check of every POST, which `ServeHTTP` runs before this route.
A dev-mode server answers the route 403, as it answers every POST but `/hubs`.
`docs/hub-view.md`'s trust section and `doc.go` say that board writes run in process beside the action table,
and the docs describe the ops, the forms, the refresh hold and the 409.

**Tests.**
`boardwrite_test.go` is `tier0`, in package `hubview`, over a real board with `SkipGit`, and posts through the server.
`TestBoardWrites` has these groups:

- The refusals are the rows of the board server's test that still apply, plus a park with neither field and an unknown op.
  Each answers 422, or 404 for the op, and leaves `board.json` byte for byte as it was.
- The stale row opens an edit form, lets another write change the title and the body, and posts a changed title alone.
  It sees 409 with the posted title, the fresh title and the fresh revision, then posts the answered form back:
  the entry holds the operator's title and the other write's body.
  It also releases a removed entry and sees 409.
  A create on a taken slug sees 409 with the posted text, no revision and no `save over it`, and lands once the slug is changed.
- The closing row marks the server closing through `life.check` and sees 409, the posted text kept and `board.json` unchanged.
- The unreadable row hands a `Hub.OpenBoard` that answers once and then fails.
  It sees 200 saying that the write landed, and a changed `board.json`.
- The fields row posts `type` on an entry with a type and an area label, and sees the type swapped and the area label, brief and body as stored.
  An unchanged body posted with `\r\n` beside an emptied brief leaves the body as stored and clears the brief.

Each form is posted as the panel drew it, so the opening digests are the panel's own.
The test adds about 0.6 seconds to a `tier0` run.

`boardwrites_linux_integration_test.go` is `tier1`, in package `viewcli`, against the built server through `startBuiltServer`.
`TestViewBoard_AppliesEachWriteKind` hands a hubforge hub to the server, loads the Board panel, and takes each op's slug and revision from its forms.
It creates a note and tasks, edits, promotes, releases, drafts, moves one task first in the queue, parks, unparks and sets a priority.
After each it reads the entry back through `boardengine.OpenHub`.
Last, it posts an edit with a revision the writes left behind and sees 409 holding the fresh title.

**ImpactSummary:** The server gains a write route to the board; `servePanel` keeps its answers, and `view.js`'s draft test changes for every panel but counts the same typed text.
