# Under full autonomy the dobby starts intake on a timer, concludes the intake agent, and lists bug notes to the orch for triage

`dobby-intake-triage` · Task · feature, dobby, board, cwd · draft

Decision record: [Sketch](decision-dobby-intake-triage.md)

Depends on: [`intake-agent-guard`](design-intake-agent-guard.md), [`config-version-skew`](design-config-version-skew.md)

Filed from the Sketch `intake-under-full-autonomy`.

Takes: intake-agent-guard's intakeagent record, start and conclude calls, hubissues' trust verdict and the outsider_text field; dobbyengine.LookupAutonomy (internal/dobbyengine/tasksetting.go); the dobby's state record (internal/dobbyengine/state.go), tick and idleCeiling (internal/dobbyengine/loop.go) and the probe interval as project-lanes leaves them; the hub settings table (boardView.hubSettingsTable in internal/boardengine/beammodes.go).
Delivers: D1's use in the dobby: a fresh trust read per listing, and the agent started over the trusted issues alone (intake-agent-guard builds D1's reads). D3 whole: beam.intake_interval_min in internal/dobbyengine/template.yaml, default 60, below 5 refused at load as beam.halt_chase_min is; one listing per interval in the prime's dobby on the owner machine under full; the last listing's time and the failed issue numbers in the state record. D4 whole: conclusion at every level on a done report, an ended strand or a passed deadline, the [dobby intake] line to the nearest live orch before the record clears. D6 whole with F21: beam.triage_wait_h, default 24, at least 1; the seen and held sets, the triage stamp, each tick's start, end, bug notes and prime level; the full-since and full-left times; the gap rule on every recording tick with the gap bound as one named constant, twice the longer of idleCeiling and the probe interval; the [dobby triage] line with new and due marks, a note entering the seen set only once the post succeeds. D11 whole: the README hub settings row with both keys as the prime resolves them and whether automatic intake runs.
Exports: the dobby's intake start, intake conclusion and triage-line sites, where hub-event-writers writes their events.

The part changes these packages:

- internal/dobbyengine (about 950 changed lines)
- internal/beamcli (about 150 changed lines)
- internal/boardengine (about 60 changed lines)
- internal/hubgeom (about 30 changed lines)
