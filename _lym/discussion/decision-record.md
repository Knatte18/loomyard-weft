## Goal

```markdown
## Seen

A darn run stood at Darn-Write with its writer idle, waiting for the parent's answer to a marked question.
`lym tender pause <slug>` reported the writer `already_idle` and the run paused, yet `lym loom status` still read `held running` at Darn-Write.
`lym fabric remove <slug>` then hung, past 60 s, waiting for the driver to go quiet, which never came.
Only after the writer's claude process was ended by hand did `fabric remove` finish, in seconds, ending the driver itself.
It left the batten run standing, and the board entry claimed as `halted · Darn-Write`.
`lym batten cancel <slug> --remove` then took about 40 s:
it spawns `lym fabric remote-teardown --wait 30s` twice and waits on them.

## Idea

Abandoning a run must finish in seconds whatever row it stands at:
a paused run, or one whose agent is idle at a question, counts as quiet for `fabric remove`,
and `batten cancel` ends the run's processes itself and leaves the remote teardown to the background, without waiting on it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - teardown-child-discard-untested (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
