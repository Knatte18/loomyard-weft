# Bind an intake vetting to the comments the operator read

`lym board intake import` took `"vetted":true` as a vouching for whatever its own fresh read of the issue found.
A comment an outsider added after the operator read the issue therefore landed on the board unvetted,
in an ordinary note that triage may turn into a task.

The vetting now names what was read.
The payload key `vetted` is replaced by `vetted_comments`, the number of comments the operator read, `0` for none.
`ImportRequest.Vetted` becomes `ImportRequest.VettedComments`, an `*int` where nil means not vetted.
`InboxIssue` gains `CommentCount`, the number of comments the fresh read found, lym's own import pointers included.
`importIssue` refuses when the two differ, writes nothing, and names the way forward:
the operator reads the new comments, or the issue again when comments were deleted,
and the import is run again with the number the operator then read.

## Design decisions

- The count includes lym's own import pointer comments, although `list --full` and the carried body leave them out.
  The operator counts what GitHub shows on the issue, so the comparison uses that number.
  `plugins/ly/skills/board/SKILL.md` says so.
- The orch never counts the comments itself: a comment added after the reading would then pass as vetted.
  `role-intake.md` and the intake autonomy stencil tell it to take the number from the operator.
  A refusal goes back to the operator, and the import is run again only with the number they then give.
- The new check sits after the untrusted-and-unvetted check and before the `into`/`slug` choice,
  and it applies to any import that carries `vetted_comments`, not only to an untrusted issue.
- Only a session that may vet (the operator's or an orch's) can pass `vetted_comments`, as it could `vetted`.
- A payload still carrying `vetted` is no longer accepted: it is not in the key list.

## Known gap

An edit of the issue body or of an existing comment goes unseen,
since `hubissues.Issue` and `hubissues.IssueComment` carry no update time.
The comment count is the only change the import can detect.
`boardcli/doc.go` and `boardengine/doc.go` state this.

## Also changed

The sentence saying that `intake import` prints the slug of the entry folded into for a fold moved from the help text to the `boardcli/doc.go` package doc.
The help text's failure wording is shortened.
The help text, the `docs/overview.md` paragraph and the package docs follow the new key.

## Tests

- `TestIntakeOutsiderIssue_StaysOffTheBoardUntilVetted` covers an unvetted import, a vetting of one comment
  against a thread that grew to two, a vetting of three against two, and the vetted import with the current count.
  It checks each refusal's wording and way forward, and that nothing is written to the board or to GitHub.
- The existing import tests and the real-GitHub test pass `vetted_comments` in place of `vetted`.

## To check by hand

- The tests in this change were not run for this description.
- `TestUnrecordedOpenIssuesOf_RealGitHub` reads real GitHub and builds its `ImportRequest` with `VettedComments: new(1)`;
  it was not run against the pinned issue.

## Merge danger

**Door:** two-way
**Blast radius:** board
