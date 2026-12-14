# Hub view Now panels: hub run counts, gate runs and the inbox read

`hub-view-now` · Task · feature, gate, landing, config, docs

Decision record: [Sketch](decision-hub-view-now.md)

Depends on: [`hub-view-frame`](design-hub-view-frame.md)

Filed from the Sketch `hub-view`.

Takes: hub-view-frame's server, hub list, panel interface and Now layout. D5 whole: the hubs panel's run counts by runfsm state, one line per run in flight, halted runs in red, the count of inbox items the operator settles linked to that hub's Now layout, smallest tile 4x2. D6 whole, with gateslot.Waiter gaining the waiting holder's worktree copied by waiterOf in internal/gateslot/pool.go, an older ticket showing its pid. D7 whole: the local expected time is the median gateslot's chooser reads, which is unexported today (runHistory and medianWall in internal/gateslot/chooser.go), so this part exports it from gateslot rather than copying it. D11's read and render: the inbox panel's items A1 to A6 grouped by kind, oldest first, with the kind filter in the URL, A1 and A2 split by the stopclass verdict at the autonomy level of the run's own beam, A2 muted and uncounted; A5's pull-request facts read through internal/landingshed, which gains the exported read it lacks today, never internal/pullrequest, with no GitHub call; A4's and A6's run links plain text. D11's actions on the items (settling, the answer form, pr-continue) come in hub-view-actions. A run another machine owns shows here from the local records alone until hub-view-actions reads its pushed records.
Delivers: The Now layout's hubs panel with counts, run lines and inbox count, the gate-runs panel with D7's progress, and the inbox panel without its actions; the view template's Now layout with those tiles; docs/hub-view.md's lines for these panels.
Exports: gateslot's expected-time read (the chooser's median by tier and gate key): called by hubview's gate-runs panel in this part, and by the chooser itself. Waiter's worktree field: written by waiterOf and read by hubview's gate-runs panel in this part. landingshed's read of a run's pull-request facts: called by hubview's inbox in this part. hubview's inbox item read and its operator-settled count: called by the hubs panel in this part and by the header's H5 in hub-view-actions.

The part changes these packages:

- internal/hubview (about 1600 changed lines)
- internal/gateslot (about 110 changed lines)
- internal/landingshed (about 90 changed lines)
- internal/viewconfig (about 10 changed lines)
- docs (about 40 changed lines)
