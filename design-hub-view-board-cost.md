# Hub view Board and Cost layouts, retiring the board server

`hub-view-board-cost` · Task · feature, board, report, process, config, docs, pattern · starting · Worktree-Create

Decision record: [Sketch](decision-hub-view-board-cost.md)

Depends on: [`hub-view-runs`](design-hub-view-runs.md)

Filed from the Sketch `hub-view`.

Takes: The Runs layout's markdown renderer, hub-view-actions' action hold that D12's board writes join, and the frame's panel interface. D12 whole: the Board layout as one panel laid out as the board README with B1 to B5, its writes in process through the board's exported methods (Board.Expecting, UpsertTaskReporting, MoveInQueue; park, unpark and priority through the upsert under checkParkChanges), the revision check under the write lock and the 409 answer showing the fresh entry beside the edit, the write handling and checks of internal/boardserve moved into hubview rather than rewritten, lym board open opening the hub's Board layout, internal/boardserve, lym board serve and board.html's served mode removed with runproc's RoleBoardServer kept for an older binary's record, board.html's file mode kept. D14's Cost steps: C1, C2, C3, C5 and C6 read through internal/reportengine, which gains the aggregate of cost by day and model with unknown-cost sessions apart, charts as SVG drawn in Go with a title on each mark. PATTERN-hub-view's entry in PATTERN.md and its tier0 scan, landing with the board server's removal as the record says. D18 whole: docs/hub-view.md completed, docs/design/gui/spec.md, docs/overview.md dropping internal/boardserve, the research study's preamble and index entry.
Delivers: The Board and Cost layouts in the view template; every board write the board server had plus queue move, park, unpark and priority; the board server, its verb and served mode gone; the reportengine daily aggregate; PATTERN-hub-view with its scan; the docs of the whole split.
Exports: reportengine's cost by day and model: called by hubview's cost-daily panel in this part. hubview's board write handler: called by the Board panel's forms in this part. hubview's Board layout URL: opened by boardcli's lym board open in this part.

The part changes these packages:

- internal/hubview (about 2800 changed lines)
- internal/boardcli (about 150 changed lines)
- internal/boardengine (about 60 changed lines)
- internal/reportengine (about 250 changed lines)
- internal/runproc (about 5 changed lines)
- internal/viewconfig (about 30 changed lines)
- docs (about 250 changed lines)
- . (about 3 changed lines)
