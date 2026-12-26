# Refuse an issue edited after the operator vetted it

`lym board intake import` bound a vetting to the number of comments the operator read.
An edit of the issue's title, body or an existing comment changed no count, so the edited text was taken in as vetted.
The import now also refuses a vetted issue when any of its texts was edited since the operator can have read it, and names each one with its time.

The operator types nothing new.
`intake start`, the intake agent's reads and an unvetted import record when each untrusted issue was first named as waiting for vetting.
An edit from that time on refuses the import.
A refusal, for an edit or for the comment count, moves the time to the refusal, so the operator's next reading counts from there.

## Design decisions

- The recorded time is the earliest the reading can count from, not the reading itself, which nothing tells.
  An edit made after the naming but before the reading is therefore refused too, once.
- A later naming never moves the time, since the operator may already have read the issue.
- Both sides of the comparison come from GitHub: the edit times, and the `Date` header of the answer that read the issue.
  The local clock plays no part.
- GitHub's REST API gives no time of last edit of an issue's text, so `Repo.IssueEdits` asks the GraphQL API.
  It is called only for a vetted import of an untrusted issue.
- The times lie in `.lym/beam/intake-waiting.json` in the prime, a never-tracked cache.
  Without it, an issue that was never edited still imports, and any edit is refused once.
- `docs/security.md` keeps the risk's item, rewritten to what is left:
  a reading from before the issue was named, and a comment deleted and replaced when GitHub's timeline does not list the deletion.
- The intake rules tell the orch that a reading from before it named the issue does not count, and never to retry a refused import on its own.

## Tests

`TestIssueEdits_NamesEachEditedTextWithItsTime` in `internal/hubissues` is new, since no test there reached the GraphQL read.
It runs over two recorded GitHub answers in the new package `internal/testkit/issuerec`.
The other cases are rows of `TestIntakeFlow`.

`TestRepo_ReadsRealGitHub` now compares the live answer for `cli/cli` issue 68 with the recording.
It needs the network and a GitHub token, and was not run.
No recording holds a deleted comment or a second page of comments, so those two paths are untested.

## Merge danger

**Door:** two-way
**Blast radius:** intake
