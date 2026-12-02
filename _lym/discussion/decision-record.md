## Goal

```markdown
Makes a change's risk rank lay the whole `loom.code` block of its review profile,
and brings the risk budget code `risk-tier-by-paths` added in line with the segment, key-name and refusal patterns.

## The rank lays only the budget

### Seen (2026-12-01)

`risk-tier-by-paths` ranks a change by the paths it touches and picks a review profile for that rank.
The rank lays only `loom.code.max_bounces` and `loom.code.hard_max_bounces` from the named profile over the run's config (`ApplyCodeBudget` in `internal/loomcli`).
It drops the profile's other keys, such as `reviewer_model` and `reviewer_fan`, and other modules' keys,
so a low-risk change still gets the full reviewer model and fan (Code-Review round 1, F6).

### Idea

Lay every `loom.code` key of the profile's block over the run's config, renaming `ApplyCodeBudget` to match,
and extend an existing broad test to cover `reviewer_model` and `reviewer_fan` rather than adding a test of its own.
Update the `template.yaml` risk comment and the `loomcli` `doc.go` Risk budget paragraph.

## Pattern gaps left in the risk budget code

### Seen (2026-12-01)

`risk-tier-by-paths`'s Code-Review round 2 reached the hard cap and was accepted with BLOCKING findings open in the risk budget code it added:

- F16: `wireLanding` repeats the literal segment name `"Code-Review"` (`internal/loomcli/sharedbootstrap.go`, beside `loomSegmentPerches` in `internal/loomcli/wiring.go`), against PATTERN-code-conventions.
- F17: two messages in `internal/loomcli/riskbudget.go` spell `gate.risk` and `loom.code.hard_max_bounces` as Go literals, against PATTERN-config-key-names.

Its third finding, F18, asked for a message test per refusal of `withRiskBudget`;
the operator decided on 2026-12-01 that tests stop covering every corner one by one, so this task adds no such test.

### Idea

- Name the segment once as `codeReviewSegment` in package `loomcli` and use it at both sites.
- Add `gateslot.RiskKey` and `RiskKeyName`, and render both keys through the key-name helpers.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - applycodeprofile-drifts-from-load-checks (class design, severity MEDIUM, open in rounds 1)
  - applycodeprofile-refusals-untested (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-door-two-way (class consistency, severity MEDIUM, open in rounds 1)
  - runprofile-doc-budget-only (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
