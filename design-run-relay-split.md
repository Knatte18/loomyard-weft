# The run relay as its own core package, with the user note for an operator-only step

`run-relay-split` · Task · enhancement, dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs

Decision record: [Sketch](decision-run-relay-split.md)

Depends on: [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`board-triage-start-verb`](design-board-triage-start-verb.md)

Filed from the Sketch `autonomy-full-module`.

Takes: run-machinery-core's halt classing and whole way forward, and board-triage-start-verb's lym board release-offers and offers kept by revised. Code facts: every file of internal/autonomyengine but release.go belongs to the relay and moves by git mv; orchroute/runpost.go, creelcli/daemon.go, orchcli/notify.go, beamcli/dobbyautonomy.go and shuttleparity/producers_test.go name its symbols; agentname.FormatScopedProgram takes RELAY with no new code; a scoped RELAY name reads as a run agent's to boardengine.IsRunAgentSession today, so the note's admission goes in internal/boardengine/taskguard.go and covers every board write verb.
Delivers: D5 whole: internal/relayengine at every level signed RELAY, routing, fallback and tended mark, the takeover of the old record and of the AUTONOMY mailbox, and the removal of the old autonomy/tick.json. D3's relay steps: the hold's reason naming the step, one user note per halt, the board's admission of the relay's name for a user note only, and the note-closing command in the knock-off, which run-machinery-core left out. D6's frame: internal/autonomyengine rebuilt as the module the dobby runs only at full, read each tick, acting through lym children under the unscoped AUTONOMY name, with its own creel client, its cache and its pinned import set; in this part it carries one step, the release offers. D7's once-a-tick call for the release offers with the minute's bound and the read of each draft before its mail. The takeover hands Offered and Pending to the module's cache, and converts an entry a build older than board-triage-start-verb left. Lines for triage, intake and tidy still go to the orch through the relay until autonomy-board-module. D11's role text on the run relay's mail beside the module's, and the glossary lines for the run relay and the answerer.
Exports: relayengine's hand-over of a line, its tick and its tick record, called by internal/beamcli, internal/orchroute and internal/creelcli in this part; the rebuilt module's per-tick call, made by the dobby's wiring in internal/beamcli in this part; lymdirs' relay directory name, read by internal/relayengine in this part.

The part changes these packages:

- internal/relayengine (about 560 changed lines)
- internal/autonomyengine (about 300 changed lines)
- internal/beamcli (about 170 changed lines)
- internal/orchroute (about 35 changed lines)
- internal/creelcli (about 30 changed lines)
- internal/orchcli (about 15 changed lines)
- internal/lymdirs (about 5 changed lines)
- internal/boardengine (about 120 changed lines)
- internal/shuttleparity (about 5 changed lines)
- internal/dobbyengine (about 130 changed lines)
- contracts/orchrole (about 30 changed lines)
- contracts/stencils (about 35 changed lines)
- internal/heddleengine (about 10 changed lines)
- pattern (about 60 changed lines)
- docs (about 40 changed lines)
