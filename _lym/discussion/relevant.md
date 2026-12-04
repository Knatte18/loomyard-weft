# Relevant files

- `internal/beamsetting/beamsetting.go` `TaskKeys`, `AutonomyOff`, `AutonomyOn`, `AutonomyFull`, `AutonomyValues` — the per-task beam keys and the level values D1 and D6 change
- `internal/stopclass/doc.go` — the settlement table's rules, which D3 extends with action rows
- `internal/dobbyengine/triage.go` `NoteView`, `TriageState`, `advanceTriage`, `postTriage`, `triageLine` — today's bug-note triage that D7 to D9 generalise
- `internal/dobbyengine/doc.go` — the dobby spec's intake and triage section
- `internal/dobbyengine/template.yaml` — the beam template comments for autonomy, triage_wait_h and the per-task keys
- `internal/loomengine/config.go` `ApplyAutonomy`, `AutonomyForcedSetting` — the raddle and discussion keys autonomy forces
- `contracts/orchrole/role-autonomy.md` — the orch's autonomy prose D5 renders the table into
- `pattern/PATTERN-config-layers.md` — reinterpretation and per-task lookup rules the rename and the triage keys follow
- `pattern/PATTERN-leaf-packages.md` — the stopclass leaf rule
- `pattern/PATTERN-daemon-wakeups.md` — the dobby loop's wake bounds that triage rides
