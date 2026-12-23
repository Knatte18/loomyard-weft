# Check each rewrite worker's model, effort and skills, and prove that only comments changed

`rewrite-worker-checks` · Task · feature, shuttle, claude, codex, process, stencil

Decision record: [Sketch](decision-rewrite-worker-checks.md)

Depends on: [`rewrite-settle`](design-rewrite-settle.md)

Filed from the Sketch `repo-rewrite`.

Takes: The splitter, anchors and kind registry of `internal/commentproof` and the lead's launch from rewrite-divide, and `settle` with its ordered checks and transcript lookup from rewrite-settle.
Delivers: D8: whole, but for the checks of `verdict` on checkers, which come in rewrite-spot-checks, and the coordinator spec's sentence that the printed Agent call wins, which comes in rewrite-file-finish. This covers the marker for the Skill calls and its wording in the Claude engine package, the ban on nested subagents, the lead's launch with its own sentences on subagent effort and skills, the skills a lead loads and the stop of a lead that did not load them, the refusals of `start` and `set` on the coordinator's skills and plugins, and the refusal of another engine.
D10: check 2 calls D8's rules and check 5 calls D11's proof, in the order D10 gives; the git guard inside a lead's subagents, as a row of the shell guard's table on a switch that only a lead's launch sets, rendered by both engines.
D11: whole, with the proof of doc files; the proof over the whole branch that `finish` runs comes in rewrite-file-finish.
`status` also prints each worker's model, effort and loaded skills as the transcript shows them.
Whether a Codex hook's payload carries `agent_id` stays unverified, as the record's constraint says, and no lead starts there.
Exports: The effort, Skill results and API error mark of a transcript entry in shuttle's transcript interface, called by check 2 of `settle` here.
The launch-spec field that replaces the standing subagent sentences and turns the git guard on, set by the lead's launch in `internal/rewriteengine` here.
The proof of `internal/commentproof` for source files and doc files, called by check 5 of `settle` here.

The part changes these packages:

- internal/shuttleengine (about 90 changed lines)
- internal/shuttleengine/claudeengine (about 330 changed lines)
- internal/shuttleengine/codexengine (about 70 changed lines)
- internal/shellguard (about 60 changed lines)
- internal/shuttleparity (about 10 changed lines)
- internal/commentproof (about 760 changed lines)
- internal/rewritecore (about 130 changed lines)
- internal/rewriteengine (about 260 changed lines)
- contracts/stencils (about 50 changed lines)
