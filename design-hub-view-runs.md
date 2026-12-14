# Hub view Runs layout with the markdown renderer

`hub-view-runs` · Task · feature, config, docs · starting · Worktree-Create

Decision record: [Sketch](decision-hub-view-runs.md)

Depends on: [`hub-view-actions`](design-hub-view-actions.md)

Filed from the Sketch `hub-view`.

Takes: hub-view-actions' action table and child runner and the frame's panel interface. D13 whole: goldmark as a new module dependency in go.mod, rendering no raw HTML, one renderer in internal/hubview that the Board layout of hub-view-board-cost reuses. D14's Runs steps: R1 to R5 and R8 as the spec draws them, the selected run a URL parameter, R5 rendering a run's tracked _lym/ records through D13's renderer and listing records not reached greyed, R8's actions run through D9's table. H1's counts and A4's and A6's run links become links to the Runs layout. The view template gains the Runs layout.
Delivers: The Runs layout with the runs, run-rows, run-halts and run-records panels at the spec's smallest sizes; the markdown renderer; live H1, A4 and A6 links; docs/hub-view.md's Runs lines.
Exports: hubview's markdown renderer: called by the run-records panel in this part and by the Board panel in hub-view-board-cost.

The part changes these packages:

- internal/hubview (about 1700 changed lines)
- internal/viewconfig (about 20 changed lines)
- . (about 4 changed lines)
- docs (about 40 changed lines)
