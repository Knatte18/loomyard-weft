# Bind an intake vetting to the comments the operator read

An issue that an account other than the hub's own wrote to is imported only once the operator has vetted it.
That vetting was a bare `"vetted":true`, which vouched for whatever the import's own fresh read found.
A comment an outsider added after the operator read the issue therefore landed unread in an ordinary note.

The import payload now carries `"vetted_comments"`, the number of comments the issue held when the operator read it.
The import is refused, with nothing written, when the fresh read finds another number.

## What changes

- `boardengine`: `ImportRequest.VettedComments`, an optional count, replaces `ImportRequest.Vetted`,
  and `InboxIssue.CommentCount` carries the number of comments the read found.
  `ImportIssue` refuses a count that differs.
  The refusal says how many of the newest comments came after the vetting, or that some were deleted,
  and its way forward is that the operator reads them and the import runs again with the new count.
- `boardcli`: `intake import` takes `"vetted_comments":<n>` and no longer knows `"vetted"`.
- The orch's intake instructions tell it to ask the operator for the count and never to count the comments itself.
  The `[dobby intake]` text, the board skill, `docs/overview.md` and the package docs follow the new key.

## Design decisions

- One key replaces the flag instead of a count beside it, so no vetting can be stated without the count it covers.
  A payload that still says `"vetted":true` is refused as an unknown field.
- The count is of every comment on the issue, the import pointers the note leaves out included,
  because that is the number GitHub shows the operator.
- The comparison sits in `boardengine`, after the check for an already recorded issue.
  Repeating a finished import stays a no-op, although the import's own pointer comment has raised the count.
- A count given for an issue only the hub's own account wrote to is compared too.
- An edit of the issue body or of an existing comment stays unseen, since the issue read carries no update time.
  A deletion matched by an addition leaves the count equal and stays unseen as well.

## Merge danger

**Door:** two-way
**Blast radius:** intake
