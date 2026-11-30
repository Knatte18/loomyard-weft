---
format: 5
approved: false
language: go
---

# Plan: llmrec kit, its engine and runner seams, and the conflict-resolved scenario in mergeresolve

Build `internal/testkit/llmrec`, the one stand-in for an LLM provider session below the Claude engine and reed, over `tmuxrec`'s tmux format.
The Claude engine and the shuttle runner take the seams a replay needs, reached only through a new `internal/shuttleengines` entry point.
The `conflict-resolved` scenario is defined in the kit, recorded by a `tier3` test in `internal/mergeresolve` over the real `Resolver.Resolve`, and replayed there in `tier1`.
This part observes the mergeresolve half of the two-module criteria; `llmrec-landing-scenarios` observes the landingshed half.

## Card Index

1 — runner-sleeps-on-clock — the runner's send settles and pane probes sleep on the SetClock clock, and the inputSleep var goes
2 — runner-run-id-source — the runner takes a run-id source that names each run directory
3 — claude-provider-seams — the Claude engine takes its session id source, provider home and config directory, and process reads as seams
4 — claude-hook-seams — the lym path, the hook stamp-time variable for events and edit records, and the capture step
5 — shuttleengines-caller-seams — the shuttleengines entry point taking caller seams and the worktree, the project-directory rule and the replay hook list
6 — tmuxrec-exports — tmuxrec exports its binding, placeholdering and replay place for llmrec
7 — llmrec-recording-format — the llmrec package, its recording format and scenario definitions
8 — llmrec-recorder — the recorder, its root comparison, refusals and secret scan
9 — llmrec-world — the replay, recording and no-recording worlds and the kit's bounded sh spawn
10 — llmrec-readers — the engine's readers over every recording in tier0
11 — conflict-resolved-scenario — the conflict-resolved fixture in the kit and its tier3 recording test in mergeresolve
12 — conflict-resolved-replay — the conflict-resolved recording and its tier1 replay in mergeresolve

## Shared Decisions

### Decision: start-point

- **Decision:** the run takes `main` after `writer-timeout-notice` lands, since that run changes `internal/shuttleengine`'s `run.go` and `wait.go` and the deadline a replay ends on; cards 1 and 2 are written against those files as they stand in the tree.
- **Rationale:** the decision record's Takes line.
- **Applies to:** cards 1, 2, 9, 12

### Decision: added entries win

- **Decision:** the parent's added entries win over the decision bodies.
  `Claude.RecordEdit` stamps from the stamp-time variable when set, else its clock (card 4), which supersedes D3's and D4's bounds that kept edit records on the wall clock.
  The D3 runner criterion is pinned as the Goal restates it: a runner with no run-id source names each run directory by a fresh id (card 2), `claudeengine.ScrubbedEnv` names the stamp-time variable, and `RecordEdit` takes it when set (card 4).
- **Applies to:** cards 2, 4, 9

### Decision: hubforge pair worktrees carry the .lym exclude

- **Decision:** checked: `hubforge.AddPairWith` goes through `Topology.Add`, which calls `fabricengine.WireJunctionsWith`, and `hubforge.ReanchorPair` calls it directly; it writes `/.lym` and `/_lym` into `.git/info/exclude` through `seedGitExclude`. No hubforge path makes a pair worktree without it, so the recorder's git view of a hubforge pair leaves out lym's own writes.
- **Applies to:** cards 8, 11

### Decision: the recording fallback

- **Decision:** card 12's recording is made by the operator through the parent.
  If the operator declines or the recording fails, card 12's implementer stops before any edit and asks its parent to record the drop of card 12 with `lym loom decision add`, as the parent's recorded fallback provides; the card is then removed with `lym loom remove-card`, and the task lands cards 1 to 11.
  Under that fallback the replay world's clock, effect firing and hook spawn land without the `tier1` rows card 12 holds, and card 10's reader test has no recording to read; the follow-up the parent files as a board note names those rows and the recording.
- **Applies to:** cards 9, 10, 12

### Decision: tier0 budget

- **Decision:** the new and widened `tier0` tests add about 3.5 seconds to one `tier0` run (cards 2 to 10 and 12), within the 60-second budget.
- **Applies to:** cards 2 to 10 and 12
