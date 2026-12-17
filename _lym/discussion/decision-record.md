## Goal

```markdown
## Seen

The git shim sits on an agent's PATH only while `shuttle.tenting` is on, so its git rules cannot be tried apart from tenter's file and network confinement.
Most of what can stall a run in daily use under tenting is git: refused `push`, `rebase`, `stash` and `--amend`, and commits through the broker.

## Idea

Give `shuttle.tenting` a third state, `shim`, that puts the git shim on the agent's PATH and sends git writes through the broker,
with no tenter confinement.
A hub can then run its agents on the shim's git rules first and turn the full tent on later.
The shim stays a convenience and never the boundary: without the tent, an agent that calls the real git by its path skips it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - boolean-spellings-refused-by-tenting-switch (class design, severity MEDIUM, open in rounds 1)
  - creel-daemon-upkeep-at-shim (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-understated (class consistency, severity MEDIUM, open in rounds 1)
  - on-to-shim-restart-stops-before-host-git-check (class design, severity MEDIUM, open in rounds 1)
  - overview-and-gui-spec-describe-old-switch (class consistency, severity MEDIUM, open in rounds 1)
  - rule-documents-tie-shim-to-tent (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
