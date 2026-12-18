## Goal

```markdown
## Seen

PATTERN.md stood at 15,522 bytes on 2026-12-18, 42 bytes under the headroom line of `internal/patternlint` (15,564, 95% of 16 KiB).
That day, two runs each had a new entry declared in their decision record, `peer-service-pairing` (PATTERN-peer-join) and `loomcli-core-records-await` (PATTERN-loom-core).
Each failed the headroom lint and stopped to ask the orch which other entries to shorten.
The orch had to split the entries between the two runs so that they would not conflict in PATTERN.md.

## Idea

Give PATTERN.md room on its own: one task shortens every long entry's wording and moves the detail to its background file, leaving the rules unchanged.
Its target is a margin under the line, such as 2 KiB.
A Discussion that declares a new PATTERN entry then also states which entries it shortens, when the entry would pass the line.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dobby-runs-only-dropped (class design, severity MEDIUM, open in rounds 1)
  - pattern-overview-dropped-exceptions (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
