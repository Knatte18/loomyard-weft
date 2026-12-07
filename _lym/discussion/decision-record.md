## Goal

```markdown
## What was seen (2026-12-07)

The operator, away from the machine on Remote Control, asked the quarry hub's orch to turn on Remote Control.
The orch could not: `/remote-control` is a Claude Code slash command only the pane takes,
and `lym orch rc-on`, which reed's RC button runs, acts on the clicking tmux client's active pane, so no agent can run it.
The ly orch's `lym creel inject` of a bare `/remote-control` was typed, but the session never showed in the operator's Remote Control list,
and it carried neither the name `orch.remote_control_name` forms nor the pane's RC mark.
Someone at the machine had to act.

## Idea

An agent asks lym to turn on Remote Control for itself, or an orch for a named strand,
and lym injects the right remote-control command: creel's `remote-control` command under the name `orch.remote_control_name` forms,
then marks the pane, as the RC button does.
A verb such as `lym orch rc-on --strand <name>` takes the strand instead of a clicking client, open to the strand itself and to an orch,
across hubs on this machine as well, so one orch can turn it on for another hub's orch.
It reports whether the session recorded its remote control connecting.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - caller-placed-only-in-cwd-hub (class design, severity MEDIUM, open in rounds 1)
  - no-pane-process-may-name-any-strand (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
