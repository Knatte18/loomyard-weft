## Goal

```markdown
The operator refused this risk on 2026-12-26: it is to be closed, not accepted.

## Seen

`lym board intake import` binds a vetting to the number of comments the operator read, in `vetted_comments` (`16a933a1f`).
An edit of the issue's text or of an existing comment after the vetting changes no count, so the edited text is taken in as vetted.
`hubissues.Issue` and `hubissues.IssueComment` carry no time of last edit.

## Idea

Read the time of the last edit of the issue's text and of each comment from GitHub.
Refuse the import when any of them is later than the operator's reading, as a new comment is refused now, and name what was edited.
The operator should not have to type more than today: find a way to know when the reading happened that asks nothing new of them.

`docs/security.md` lists this risk under Open risks: remove its item, or rewrite it to what is left.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - timed-start-records-named-issue-as-new (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
