---
round: 1
focus:
  - "internal/hubview actions.go, runaction.go, lifecycle.go and server.go: does D1's hold cover every path (child past the wait bound, in-process autonomy write, re-exec, idle exit, SIGTERM stop, a failed spawn or runproc registration), is each outcome written before the hold is released, and does the end action signal only the one child it names?"
  - "checkAction and the action table against D9 and D3: is every argument of every row checked against the hub's records before a child starts, per hub, including a run another machine owns, and does childEnv drop every session variable the tree sets today?"
  - "Dev mode (dev.go, state.go, internal/viewcli/open.go and hubs.go): do D15's bounds hold on every start, switch and re-exec path (POST refusal bar /hubs, port separation, dev-marked paths dropped, the wait for actions in flight)?"
  - "internal/fabriccli/anchor.go and anchordeps.go with internal/runproc: does the move wait for a live view-action record of exactly the owners it ends, and do the registered owners of the view's children match the ones the wait lists?"
  - "internal/viewcli/runs.go, internal/fabricengine/snapshotorigin.go and internal/pairteardown: for a run owned elsewhere, does every fact shown come from the pushed records with its push age, and does what the diff leaves unread match D3 and PATTERN-owner-machine?"
  - "Header and farm panel (header.go, farm.go, internal/viewcli, internal/hubgeom/autonomyset.go): does each switch write what D8 and D10 name and redraw from the setting, does one unreadable record leave the rest of the page rendering, and did the moved autonomy setter and throttle reader keep the behaviour of their old callers?"
  - "Changes beyond the decision record's package list and the last commits (cmd/lym/tierpurity_test.go, internal/gaterun, internal/pairteardown, internal/testkit/sshkit, pattern/): is each needed, and does any exemption or edited test loosen what a check or test held before?"
  - "The tests of the acceptance criteria (viewcli integration tests, hubview lifecycle and server tests): does each drive the case its criterion names, including the child and autonomy write held across a binary replacement?"
---

Seed focus for round 1, set from the decision record, the plan and the diff's file list; the diff itself has not been reviewed.
