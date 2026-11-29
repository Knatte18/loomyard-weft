# llmrec kit, its engine and runner seams, and the conflict-resolved scenario in mergeresolve

`llmrec-kit-seams` · Task · enhancement, testkit, claude, shuttle, landing · draft

Decision record: [Sketch](decision-llmrec-kit-seams.md)

Depends on: [`writer-timeout-notice`](design-writer-timeout-notice.md)

Filed from the Sketch `recorded-llm-session-standin`.

Takes: main after writer-timeout-notice lands, since that run changes internal/shuttleengine's run.go and wait.go and the deadline behaviour a replay ends on. The decision record whole, with its added entries winning over the decision bodies: D3's seams in full, including the parent's added entry that Claude.RecordEdit's stamp joins the stamp-time seam, so the later rule for the D3 runner criterion is: tier0 assertions pin that a runner with no run-id source names each run directory by a fresh id, that claudeengine.ScrubbedEnv names the stamp-time variable, and that RecordEdit takes the stamp-time variable when set, else its clock (the record's bullet predates that entry; the parent is asked to replace it). D3's and D4's bounds that keep edit records on the wall clock are superseded by the same entry. The plan checks that every hubforge pair worktree carries the .lym exclude.
Delivers: D3 whole: the Claude engine's seams (session id source, lym path, provider home and config directory for every reader, process reads, stamp-time variable for the events hook and RecordEdit, capture step) and the stamp-time name in ScrubbedEnv; the internal/shuttleengines entry point taking caller seams and the worktree, and the exposed project-directory rule; the runner's run-id source and the send-settle and pane-probe sleeps on the SetClock clock, the inputSleep-swapping tests moved onto the clock. D1, D2, D4 and D5's kit steps: internal/testkit/llmrec with the recording format, the recorder (capture-directory watch, snapshots, git-view root comparison, refusals, raw and JSON-escaped secret scan), the replay world (real runner, engine set, reed over tmuxrec's replay, replay clock, effects, the bounded sh spawn with its environment, committer), the world with no recording, the D4/D5 tier0 reader test, and the testkit os/exec exemption for llmrec alone; tmuxrec's call matching, binding and placeholdering exported. D5's and D6's mergeresolve steps: the conflict-resolved fixture in the kit, its tier3 recording test over the real Resolver.Resolve on a hubforge hub, its recording under the kit's testdata, and its tier1 replay. Of the two-module criteria, this part observes the mergeresolve half; llmrec-landing-scenarios observes the landingshed half.
Exports: llmrec's recording, recorder, world, no-recording world and scenario-definition API; the internal/shuttleengines caller-seam entry point and project-directory rule; tmuxrec's exported matching and binding helpers

The part changes these packages:

- internal/shuttleengine/claudeengine (about 320 changed lines)
- internal/shuttleengines (about 90 changed lines)
- internal/shuttleengine (about 120 changed lines)
- internal/testkit/tmuxrec (about 80 changed lines)
- internal/testkit (about 10 changed lines)
- internal/testkit/llmrec (about 1900 changed lines)
- internal/mergeresolve (about 300 changed lines)
