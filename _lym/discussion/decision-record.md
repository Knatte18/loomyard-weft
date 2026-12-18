## Goal

```markdown
## Seen

Intake keeps an issue from an untrusted account off the board until the operator vets it, so outsiders cannot write notes.
But nothing caps how many such issues intake handles.
Every timed intake (`beam.intake_interval_min`) lists all open issues page by page,
and the intake agent's start names each waiting issue's number.
A flood of thousands of issues on the hub's repository would make every intake slow,
fill the agent's prompt with numbers, and spend GitHub API calls each hour, unattended nights included.

## Idea

- Name waiting issues by count and the first few numbers only, never the whole list.
- Above a threshold of untrusted open issues, skip the agent start and post one line to the orch,
  so a flood costs one notice and no agent run.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - overview-claims-no-listing-names-whole-list (class consistency, severity MEDIUM, open in rounds 1)
  - prompt-lists-each-waiting-issue (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
