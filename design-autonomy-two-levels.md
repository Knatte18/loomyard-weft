# Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off

`autonomy-two-levels` · Task · enhancement, dobby, reconcile, config, drift, loom, profiles, fabric, board, reed, shed, arbiter, orch, heddle, pattern, docs

Decision record: [Sketch](decision-autonomy-two-levels.md)

Depends on: [`run-machinery-core`](design-run-machinery-core.md), [`drift-config-stale-reinterpret`](design-drift-config-stale-reinterpret.md)

Filed from the Sketch `autonomy-full-module`.

Takes: run-machinery-core landed: the table holds no run-machinery or run-stop row but the four setting rows, and no held verdict. Code facts: the registry of reinterpretations is internal/configreg/configreg.go, the import allowlist of internal/hubreconcile admits internal/dobbyengine and internal/configreg but not internal/stopclass, internal/driftengine or internal/runprofile, so the cell fold lives in internal/dobbyengine beside autonomycells.go; a new worktree's records are made in internal/fabricengine (weftwiring.go and forkrecords.go), which writes D10's tracked marker.
Delivers: D1 whole. D2's settings bullets: orch-wake, discussion, raddle-proposal and drift-judge go, beam.orch_wake_batched and the four settings decide at every level, and drift.judge_ask_parent defaults to true. D4 whole: the new table with its verdicts operator, orch and module, the note-to-task row in place of the note rows, and the overrides it allows; the code that acted on lym for intake, the triage agent and the tidy removal acts on module from now on, and the orch's role text takes a note step only on a mail. D10 whole, the drift carry with its markers and the one notice included; it lands in the same part as the removal of off, since the config check refuses a layer holding off once the level is gone. D11's renderers, the status bar's and hub view's toggles, the level scan, and the role files' and board-policy skill's use of note-to-task. The glossary lines that name the levels lose off here; D12 as a whole is checked in autonomy-board-module. D11's sentences on the run relay's mail are run-relay-split's, and its Knock-offs rule is autonomy-board-module's.
Exports: stopclass.VerdictModule and the note-to-task action, read in this part by the triage, intake and tidy steps of internal/dobbyengine; the tracked marker's name in internal/fabriclayout, written by internal/fabricengine and read by the carry in this part.

The part changes these packages:

- internal/stopclass (about 250 changed lines)
- internal/dobbyengine (about 560 changed lines)
- internal/hubreconcile (about 230 changed lines)
- internal/configreg (about 15 changed lines)
- internal/fabricengine (about 65 changed lines)
- internal/fabriclayout (about 10 changed lines)
- internal/driftengine (about 120 changed lines)
- internal/runprofile (about 40 changed lines)
- internal/loomengine (about 55 changed lines)
- internal/loomcli (about 50 changed lines)
- internal/hubgeom (about 40 changed lines)
- internal/beamsetting (about 15 changed lines)
- internal/beamcli (about 50 changed lines)
- internal/reedengine (about 20 changed lines)
- internal/reedcli (about 10 changed lines)
- internal/sheddriver (about 30 changed lines)
- internal/arbiterstop (about 15 changed lines)
- internal/shedarbiter (about 15 changed lines)
- internal/boardengine (about 30 changed lines)
- internal/viewcli (about 10 changed lines)
- internal/autonomyengine (about 25 changed lines)
- internal/orchroute (about 10 changed lines)
- internal/pawlengine (about 5 changed lines)
- contracts/orchrole (about 30 changed lines)
- contracts/specs (about 20 changed lines)
- internal/heddleengine (about 20 changed lines)
- pattern (about 20 changed lines)
- docs (about 60 changed lines)
