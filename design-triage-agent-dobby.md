# The dobby starts, concludes and hands on a cold triage agent at full autonomy

`triage-agent-dobby` · Task · feature, dobby, orch, config, shuttle, stencil, heddle, docs, landing · draft

Decision record: [Sketch](decision-triage-agent-dobby.md)

Depends on: [`triage-strand-guard`](design-triage-strand-guard.md), [`spawn-fits-window`](design-spawn-fits-window.md)

Filed from the Sketch `full-triage-agent`.

Takes: The first part's exports: `agentname.RoleTriage`, `hubgeom.TriageRecordPath`, and `boardengine.TriageRecord` with its JSON keys `strand` and `listing`, and the triage strand's board guard in force. D1, D3, D4, D6, D7 and D8 whole; D2 bar the `agentname` constant; and D5's clause that the dobby writes the triage record at the start and removes it at the conclusion. The code follows the piecer: its own file beside `internal/dobbyengine/piecer.go`, which with `triage.go` stays under the file-length cap; in-flight state in the dobby's state record; a conclusion step of its own each tick as `piecerStep` is; seams wired in `internal/beamcli` as `dobbyPiecerDeps` is; the keys declared in `internal/beamsetting`, defaulted in the dobby's config template, and left out of a run's settings and of the landing's config-change notice in `internal/landingshed/finalize.go` as the piecer's keys are; the role in `internal/agentconfig` and in the `internal/shuttleparity` producer table. No context cap on the launch.
Delivers: At `full` a `[dobby triage]` line starts one cold triage agent in place of a post to the orch, at most one per dobby; its settle lands as one `lym-settle` event delivered by the line's level, and an escalate, an unreadable report or the deadline owes the orch the line, posted until it posts; the three `stopclass` rows; the two worktree-wide keys; `triage` strands among the deciding callers of `internal/hubevents`; the stencil; the orch texts, `docs/overview.md` and the glossary line.
Exports: `stopclass.ActionTriageAgentStart`, `ActionTriageAgentDarn` and `ActionTriageAgentSkip`; `beamsetting.TriageAgentKey` and `TriageAgentTimeoutMinKey`; `agentconfig.RoleTriage`; the stencil `contracts/stencils/beam/beam-template-triage-agent.md`.

The part changes these packages:

- internal/dobbyengine (about 1100 changed lines)
- internal/beamcli (about 40 changed lines)
- internal/beamsetting (about 10 changed lines)
- internal/stopclass (about 30 changed lines)
- internal/hubevents (about 8 changed lines)
- internal/agentconfig (about 4 changed lines)
- internal/landingshed (about 4 changed lines)
- internal/shuttleparity (about 25 changed lines)
- internal/hubgeom (about 4 changed lines)
- internal/heddleengine (about 2 changed lines)
- contracts/stencils/beam (about 85 changed lines)
- contracts/orchrole (about 40 changed lines)
- docs (about 30 changed lines)
