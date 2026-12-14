# Hub view actions: verbs as children, header, farm switches, inbox actions and dev mode

`hub-view-actions` · Task · feature, process, fabric, cwd, dobby, gate, farm, docs · starting · Worktree-Create

Decision record: [Sketch](decision-hub-view-actions.md)

Depends on: [`hub-view-now`](design-hub-view-now.md)

Filed from the Sketch `hub-view`.

Takes: hub-view-frame's server and hub-view-now's panels and inbox read. D1's remaining steps: the re-exec and the idle exit held while any action is in flight (a D9 child, the D10 autonomy setter, and later D12's board writes through the same hold), one server lock over an action's start and the watch loop's checks, the closing mark and its 409 answering every new action but D9's end action, the hung autonomy child's process id named on the switch, in the 409 and in D15's waiting note, proc.ReapInheritedChildren before a child starts. D3's last step: a run another machine owns rendered from its pushed records through an export internal/fabricengine gains, with the age of its last push, and its actions disabled with a tooltip naming the owner machine. D8 whole: the farm panel, each farm machine row's throttle switch running lym gate farm throttle, the farm switch writing gate.farm.enabled and the placement picker writing the prime's beam.gate_host through lym config children with D10's --why, the beams and tasks overriding beam.gate_host listed through an export of internal/dobbyengine; the throttle record's reader moves from internal/gatecli/farmthrottle.go into internal/gateslot so hubview reads it through its owner and gatecli keeps calling it. D9 whole: the fixed action table, checked arguments, the child environment with every lym session variable dropped, 422 refusals under the item, actionChildWaitBound, the waiting goroutine keeping the outcome, the end action through runproc.EndRecord, the runproc role view-action and the record removal runproc gains, and lym fabric anchor's move waiting while an owner it ends holds a live view-action record. D10 whole: H1 to H5, the autonomy setter moved from internal/beamcli/autonomytoggle.go into internal/hubgeom taking its caller's location and --why and handing back the child's pid, reedengine.RequestBarRefresh after the write, the tenting switch in the default layer showing on and off; H1's links stay plain until hub-view-runs. D11's actions: A1's settling actions, A3's answer form, A5's pr-continue, all through D9. D15 whole: --dev on serve and open, the dev directory read per request with reload, its layouts serving every hub, the restart between modes waiting as D1's re-exec waits, the POST refusal bar /hubs, the dev header mark, the port separation and dev-marked hub paths dropped by a serve without --dev. D16: D16's part 1 is filed as hub-view-frame, hub-view-now and this part, so its Review reads the view template after this part lands, holding the Now layout alone.
Delivers: Every action of the Now layout running as the operator through the action table; the header H1 to H5 with the autonomy and tenting switches; the farm panel with its throttle, farm and placement switches; the inbox's actions; dev mode; runproc's view-action role and record removal; the anchor move's wait; docs/hub-view.md's actions, trust bound and dev mode.
Exports: runproc's RoleViewAction and its record removal: called by hubview's action runner in this part, and the role read by fabriccli's anchor wait in this part. hubgeom's moved autonomy setter: called by beamcli's autonomy verb and by hubview's autonomy switch in this part. fabricengine's read of another machine's pushed run records with the push age: called by hubview's run read in this part. dobbyengine's listing of the beams and tasks whose own beam.gate_host overrides the prime's: called by hubview's placement picker in this part. gateslot's moved throttle record reader: called by gatecli's throttle status and by hubview's farm panel in this part. hubview's action table and child runner: called by the inbox, header and farm panel in this part, and by R8 in hub-view-runs.

The part changes these packages:

- internal/hubview (about 2700 changed lines)
- internal/viewcli (about 250 changed lines)
- internal/runproc (about 70 changed lines)
- internal/fabriccli (about 90 changed lines)
- internal/fabricengine (about 150 changed lines)
- internal/hubgeom (about 250 changed lines)
- internal/beamcli (about 20 changed lines)
- internal/dobbyengine (about 60 changed lines)
- internal/gatecli (about 40 changed lines)
- internal/gateslot (about 60 changed lines)
- docs (about 60 changed lines)
