# Autonomy levels off, halts and full decided by one settlement table, and triage cadence per beam

`autonomy-table` · Task · feature, orch, dobby, config, reconcile, arbiter, loom, shed, cwd, board, reed, slack, batten, testkit, heddle, docs, pattern · draft

Decision record: [Sketch](decision-autonomy-table.md)

Depends on: [`board-parked-entry`](design-board-parked-entry.md)

Filed from the Sketch `autonomy-levels-rules`.

Takes: The Sketch's decision record, D1 to D10 with its added decisions, and board-parked-entry once it lands: that task adds a park to board entries and leaves a parked note, or a note under a parked project, out of today's triage listing (dobbyengine's NoteView.Parked) and out of full autonomy's releases in role-autonomy.md; the covered notes of D6 keep that exclusion, and the triage how-to that moves into role-triage.md under D9 keeps its park skips.
Delivers: D1 to D5: the level names off, halts and full declared once in internal/stopclass and taken by beamsetting, dobbyengine and orchengine (whose int level goes); the toggle, bar words, labels, settings view, launch lines and beam template comment in the new names; the beam and profiles reinterpretations and the once-per-machine carry, applied by hubreconcile's walk and matching booleans as well as text; the alias reader for stamped records; the action rows of D3 beside the stop class rows, with one unread level per row; every level branch (arbiterstop, shedarbiter, loomcli, shedadapters' Bouncer bound, sheddriver, dobbyengine's severe posts and intake gate, orchcli, hubgeom, slackcli, battencli and the drift and pawl wiring) asking the table; the table rendered into role-autonomy.md by orchengine.RenderRoleFile and compared with a block in docs/overview.md by test. D6 to D10: the four triage keys in beamsetting.TaskKeys, read through dobbyengine's per-task lookup, with template comments and the settings view; triage seams apart from the intake's, wired by beamcli into every dobby, each listing only its own beam's covered notes to its own orch with its own triage memory; D8's line rule; one line per level asking by the table's darn-from-triaged-notes verdict; contracts/orchrole/role-triage.md (new) and orch-role.md's pointer to it; the glossary lines of D10.
Exports: stopclass's level names, alias reader, action rows with a per-level verdict lookup and the markdown renderer; the four triage key constants in beamsetting.TaskKeys and their dobbyengine lookups; contracts/orchrole/role-triage.md; PATTERN-autonomy-table.

The part changes these packages:

- internal/stopclass (about 350 changed lines)
- internal/dobbyengine (about 890 changed lines)
- internal/beamcli (about 310 changed lines)
- internal/orchengine (about 120 changed lines)
- internal/hubreconcile (about 60 changed lines)
- internal/configreg (about 30 changed lines)
- internal/beamsetting (about 45 changed lines)
- internal/arbiterstop (about 40 changed lines)
- internal/shedarbiter (about 15 changed lines)
- internal/loomcli (about 60 changed lines)
- internal/sheddriver (about 40 changed lines)
- internal/shedadapters (about 20 changed lines)
- internal/shedrecipe (about 5 changed lines)
- internal/orchcli (about 25 changed lines)
- internal/hubgeom (about 40 changed lines)
- internal/boardengine (about 55 changed lines)
- internal/reedengine (about 20 changed lines)
- internal/slackcli (about 5 changed lines)
- internal/battencli (about 5 changed lines)
- internal/testkit/envkit (about 5 changed lines)
- internal/heddleengine (about 20 changed lines)
- contracts/orchrole (about 200 changed lines)
- docs (about 110 changed lines)
- README.md (about 20 changed lines)
- PATTERN.md (about 2 changed lines)
- pattern (about 7 changed lines)
