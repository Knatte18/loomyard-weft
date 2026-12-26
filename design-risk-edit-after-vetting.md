# Refuse an issue edited after the operator vetted it

`risk-edit-after-vetting` · Task · enhancement, board · starting · Worktree-Create

Depends on: [`accepted-risks-on-page`](design-accepted-risks-on-page.md), [`risk-unmarked-outside-text`](design-risk-unmarked-outside-text.md)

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
