## Goal

```markdown
## What was seen

`<wt>/.lym/reed.json` stores each strand's `cmd` and `resumeCmd`,
and reed replays them in a pane shell outside every tent on resume or relaunch
(`reedengine/state.go`, `reedengine/lock.go`).
A tented agent can edit the file and drop the tenter wrap at the strand's next revival.
The file cannot be read-only to the agent, since lym verbs the agent calls write it.

## Idea

At every revival or relaunch, reed rebuilds the tenter wrap from `shuttle.tenting` and the hub's `_tenter/`,
never trusting a wrap read from `reed.json`;
or reed stores the unwrapped line and always wraps it at start.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 3: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-3-review.md; fixer report: _lym/reviews/code/round-3-fixer-report.md.
  - revived-line-runs-from-session-writable-launch-script (class consistency, severity MEDIUM, open in rounds 2, 3)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7b10b5 -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run reed-replay-rewrap: Keep every revived line inside tenter: no field of reed.json can be trusted to exempt a strand. The fixer rewrites the landing summary's "until their owners replace them" so it says these strands stay tented until the lym build changes, and states that an opened session's end steps run inside tenter after a revival.
<!-- /lym:ruling arbiter-r1-7b10b5 -->

<!-- lym:ruling arbiter-r2-f23a98 -->
- Ruled by arbiter on 2026-12-11, on finding F9, at round 2 at Code-Bouncer of run reed-replay-rewrap: Accept the gap for this task and change no code. The fixer adds a statement to _lym/landing/summary.md under ## Design decisions: a revived or launched line runs from a launch script at <anchor>/.lym/reed/launch/<guid>.sh, and a tented process of the worktree may still rewrite it between reed writing it and the pane's shell sourcing it. The statement adds that closing this is left to a later change.
  Follow-up work outside the run, filed as the board note reed-replay-rewr-followup-f23a98 (Close the reed launch-script window tented sessions can rewrite).
<!-- /lym:ruling arbiter-r2-f23a98 -->
