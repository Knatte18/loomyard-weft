# The answerer: a cold agent that answers a run's question at full, and level drops applied per item

`autonomy-answerer` · Task · feature, dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil · draft

Decision record: [Sketch](decision-autonomy-answerer.md)

Depends on: [`autonomy-executors`](design-autonomy-executors.md)

Filed from the Sketch `autonomy-module`.

Takes: autonomy-core's dispatch and D4 relay, and autonomy-executors' rows and executors. Builds D11 whole: the answerer-start row, beam.answerer and beam.answerer_timeout_min as per-worktree keys read through dobbyengine's lookup, the answerer's start through shuttleengine in a pane with its stencil under contracts/stencils/autonomy, its verdict file, deadline and settle on the piecer's model, the relay of an answer and the hand-on through D4, and its launch's shell guard (a new Spec field beside DenyPublish, a shellguard switch and rows, applied by claudeengine and codexengine) with deny rules for any write outside its verdict file. Builds D12 whole: autonomy-core's dispatch already reads the level per item; this part pins the drain at off and relays an answerer's verdict only when answerer-start still gives lym at the level read when the verdict settles. It also carries the table test and the stopclass test, which see every row and item kind only once the earlier parts have landed.
Delivers: At full a run's question is answered within its own records by a guarded cold agent, or handed to the orch with its reason; a level change applies to the next item and to a verdict settled after it.
Exports: the answerer's Spec guard field and shellguard switch (set by the module's answerer spec, applied by claudeengine and codexengine, in this part); beam.answerer and beam.answerer_timeout_min (read by the module's answerer start, in this part); stopclass's answerer-start row (asked by the module, in this part)

The part changes these packages:

- internal/autonomyengine (about 600 changed lines)
- internal/shuttleengine (about 60 changed lines)
- internal/shellguard (about 120 changed lines)
- internal/shuttleengine/claudeengine (about 80 changed lines)
- internal/shuttleengine/codexengine (about 60 changed lines)
- internal/shuttleparity (about 20 changed lines)
- internal/dobbyengine (about 80 changed lines)
- internal/beamsetting (about 20 changed lines)
- internal/hubgeom (about 10 changed lines)
- internal/beamcli (about 80 changed lines)
- internal/stopclass (about 30 changed lines)
- docs (about 5 changed lines)
- contracts/stencils (about 10 changed lines)
- contracts/stencils/autonomy (about 80 changed lines)
