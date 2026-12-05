# Relevant files

- `internal/dobbyengine/triage.go` `triageLineGoes`, `triageStep`, `postTriage`, `triageLine`, `NoteView.covered` — where a line at `full` turns into a triage agent's start
- `internal/dobbyengine/piecer.go` — the cold-agent start, in-flight state, verdict and owed-line model the triage agent follows
- `internal/beamcli/dobbytriage.go` `hubTriageDeps`, `triageNotes` — the triage seams and the line's post to the orch
- `internal/beamcli/dobbyagents.go` `dobbyPiecerDeps` — where the piecer's seams are wired, beside which the triage agent's go
- `internal/stopclass/actions.go` `actionTable`, `actionOrder`, `Decide` — gains the three triage-agent rows
- `internal/boardengine/intakeguard.go` `checkIntakeStrand`, `IntakeListing` — the net-change guard the triage strand's guard mirrors
- `internal/boardengine/taskguard.go` `checkTaskCreation`, `IsRunAgentSession` — refuses task creation by a run agent; gains the triage strand's pass
- `internal/boardcli/cli.go` — wires the intake listing reader by role; the triage listing reader goes beside it
- `internal/hubevents/importance.go` `callerOf` — the deciding callers whose events reach the digest
- `internal/agentname/agentname.go` — the role constants, gaining `triage`
- `internal/dobbyengine/template.yaml` — the piecer's keys, beside which the triage agent's go
- `contracts/stencils/beam/beam-template-piecer.md` — the piecer's prompt, the shape of the triage agent's
- `contracts/orchrole/role-triage.md` — the full-stamped triage rules the agent applies
- `contracts/orchrole/role-autonomy.md` — the seating table and the Releasing notes `depends_on` and release rules
- `internal/heddleengine/board-policy.md` — the board policy's Tasks rules for bundling and release
- `internal/heddleengine/glossary.md` — gains the triage agent line
