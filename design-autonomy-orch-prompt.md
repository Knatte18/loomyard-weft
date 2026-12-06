# One orch prompt at every level: remove role-autonomy.md, docs, glossary and PATTERN

`autonomy-orch-prompt` · Task · enhancement, orch, stencil, dobby, docs, heddle, pattern · draft

Decision record: [Sketch](decision-autonomy-orch-prompt.md)

Depends on: [`autonomy-answerer`](design-autonomy-answerer.md)

Filed from the Sketch `autonomy-module`.

Takes: The module's mail (autonomy-core), the Go and stencil seats of the level-bound rules (autonomy-executors) and the answerer (autonomy-answerer). Builds D5 but its release re-read clause, which autonomy-executors builds: removes role-autonomy.md, role-autonomy-levels.md and role-cold-agents.md and their embeds and marker rows, the level line WithLaunchFacts appends, and AutonomyTableAt's use in the role file; RenderRoleFile deletes a stale copy of each; orch-role.md gains the AUTONOMY rule and the level-free rules D5 lists, and its pointers and those of role-triage.md, role-slack.md, role-chases.md, role-run-calls.md and beamcli's help text are rewritten; role-triage.md's full-stamped rules move into the triage agent's stencil. Builds D13 whole, both PATTERN changes, and the overview's Autonomy prose as the docs on the split's work as a whole.
Delivers: The orch's prompt is the same at every level, and the docs, glossaries and PATTERN describe the autonomy module.
Exports: no new symbol, field or flag

The part changes these packages:

- internal/orchengine (about 120 changed lines)
- contracts/orchrole (about 250 changed lines)
- contracts/stencils (about 5 changed lines)
- contracts/stencils/beam (about 60 changed lines)
- internal/beamcli (about 10 changed lines)
- docs (about 60 changed lines)
- internal/heddleengine (about 20 changed lines)
- pattern (about 50 changed lines)
- . (about 4 changed lines)
