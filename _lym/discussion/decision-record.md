## Goal

```markdown
## Seen (2026-12-01)

The Finalize time study (`docs/research/speed/finalize-time-2026-12-01/report.md`) counted 102 `memory guard killed` lines in the gate logs of 11-29 to 12-01.
All came from the memory guard's own tests, so a count of log lines does not tell whether a real gate run was killed.
The gate run record has no field for a kill.

## Idea

Record in each gate run record whether the memory guard killed the run, and which process it killed, so a study or report reads real kills from the record.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - guardkill-shape-change-no-protocol-bump (class consistency, severity MEDIUM, open in rounds 1)
  - merge-danger-door-two-way-wrong (class consistency, severity MEDIUM, open in rounds 1)
  - merged-copies-drop-guard-kills (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
