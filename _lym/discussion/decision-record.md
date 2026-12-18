## Goal

```markdown
On 2026-12-18 the code review of `finalize-gate-reruns-same-head` escalated with cause `decision` at 11:23:02.
The run's arbiter accepted the round at 11:23:05 and the run went on to Describe.
The orch still got a `[run watch]` line, mail #9234, saying the run was halted and awaiting the parent at Code-Bouncer, and no line saying the arbiter had settled it.
The orch acted on that line and recorded a ruling on F3 that contradicted the arbiter's accept, then had to withdraw it.

Idea: before the autonomy module forwards a run-watch line naming an escalation, it reads the round's `round-<n>-circling-decision.md`.
When that file says `settled: true`, it forwards the arbiter's one settled line instead, or nothing.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - pairrunstate-wiring-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
