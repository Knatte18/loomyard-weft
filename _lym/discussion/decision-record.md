## Goal

```markdown
Imported from [issue #442](https://github.com/Knatte18/loomyard/issues/442).

Seen: in a hub's prime orch session, Claude Code's session title showed the first line of lym's launch prompt, 'Load these skills now, all in this one turn, with one Skill tool call each, in this order: scribe:pr...', instead of the strand name '<shortname>:orch'. The operator noticed it after the orch had relaunched itself through 'lym claude account set <letter>' in the prime, which resumes the session on the new account; the first launch prompt was the same text, so the title may have come from either launch. Workaround: the operator typed '/rename <shortname>:orch' in the session. Expected: lym names every session it launches by its strand name (orch, beam orch, run agents), at the first launch and on every relaunch or resume, so the operator never sees the launch prompt as the title.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): No test seam: launch lines already name every session; the reported title is not reproducible from lym's launch or transcript

Decision: Change no code. Every lym launch and resume passes --name with the strand name, every transcript on this machine carries it, and reed's name watchdog repairs a drift. The title the operator saw most likely came from Claude Code's own display, such as the Remote Control session list, which lym does not set. The run lands its findings in the change description and stops.

Rationale: The run found no defect in lym and no transcript with the skill-load text as its title; a change without a reproducible fault would be guesswork.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - summary-remote-control-title-source (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
