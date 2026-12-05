# The piecer: a cold agent per run notice or chase at full, and the orch's seating of calls

`full-piecer` · Task · feature, dobby, orch, stencil, shuttle, docs · running · Code-Burler-Review

Decision record: [Sketch](decision-full-piecer.md)

Filed from the Sketch `full-autonomy-real-rules`.

Takes: The operator's added entry of 2026-12-05 on D1's piecer, with the later entry seating calls by role: at full the dobby starts one cold piecer per run notice or chase, after dropping a stale stop whose run has moved on; its model is a config key read by the dobby, default Haiku 5.5 under 100k context, upgradable to Sonnet by config alone; its verbs are resume, respawn, creel nudge, goto and hold, each asking its settlement-table row; it never takes a content or design call, escalates to the orch on any doubt or for a stop needing the view across runs, and never takes a stop the arbiter could not settle; each call records a hub event with actor piecer and class lym-settle. D9's seating as that later entry gives it, written into contracts/orchrole/role-autonomy.md: tackler, arbiter (D3, the D4 extra round, D6 hand-backs), piecer, and the orch's own calls, note triage included until full-triage-agent seats it.
Delivers: A run notice or chase at full settles through a cheap cold agent, and the orch's role text seats every call by role.
Exports: the piecer role, its stencil and its model key

## Operator decision (2026-12-05): tackler and piecer are two roles

The tackler and the piecer stay two roles for now.
The tackler is shed's: it settles a run's own stops inside the run, as it does today.
The piecer is the dobby's: it settles run notices and chases across runs.
The two share one cold-agent spawn path and one form of model key.

The part changes these packages:

- internal/dobbyengine (about 500 changed lines)
- internal/beamcli (about 150 changed lines)
- internal/stopclass (about 60 changed lines)
- internal/agentconfig (about 20 changed lines)
- contracts/stencils (about 150 changed lines)
- internal/shuttleparity (about 20 changed lines)
- contracts/orchrole (about 60 changed lines)
- docs (about 40 changed lines)
