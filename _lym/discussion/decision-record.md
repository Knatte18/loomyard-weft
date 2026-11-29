## Goal

```markdown
Seen in jacquard-start-refusal, Code-Review round 1, finding F3, accepted as a gap.
Its Delivers clause and D4 ask that a tapestry run, and a jacquard run re-seeded as tapestry, each run Discussion on resume.
The landed tests stop at Discussion-Write before `lym loom resume`, and none reaches the Stuck reason's batten-pair case.

Idea: a tier-2 test using the loomcli tmux smoke fixtures and the providerless shuttle config.
For each case it follows `lym loom goto --to Discussion-Write`, `lym loom start` where needed and `lym loom resume`,
then asserts the status file shows Discussion-Write running.
First check that the providerless config lets Discussion-Write start without an LLM.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - reseeded-row-passes-without-resume (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
