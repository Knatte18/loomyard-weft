# Remote teardown tests: a true doc comment and a pinned error chain

Two test-only fixes in `internal/fabricengine`. No production code changes.

**The doc comment of `TestRemove_UnreachableOriginFailsClosed` now matches its assertions.**
The comment said that `Remove`, with an unreachable origin, leaves both worktrees and both branches in place.
The test body asserts the opposite for the worktrees: both are gone after the failed remote archive.
The comment now says what the test pins: `Remove` errors, removes both worktrees and keeps the weft tip under its local archive tag.

**The error chain of a failed owed tag push is pinned.**
`pushOwedTagsByRule` pushes the archive tags that an earlier teardown left on this machine alone.
When its read of origin's archive tags fails, it returns an error wrapping `ErrArchiveFailed`, and no test asserted that the read's own error stays in the chain.
A new row of `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`, `AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError`, plants an owed local archive tag and points the weft origin at a missing repository.
It then asserts that the returned error wraps `ErrArchiveFailed` and that `gitexec.IsTransportFailure` still finds the git transport failure in it.
The row reaches the function through a new `PushOwedTagsForTest` in `export_test.go`, which runs it with no lock taken.

## Design decisions

- No bug is fixed. Every return path of `pushOwedTagsByRule` already wraps the read's error with `%w`, so the new row passes on the code it was written against.
- The row checks the transport error with `gitexec.IsTransportFailure` and not with a bare `errors.Is`. The git error comes from a real `ls-remote` against a broken origin, so the test holds no sentinel to compare with `errors.Is`. `IsTransportFailure` finds the `*gitexec.GitError` in the chain with `errors.As`, and its sibling row `AnUnreachableOriginNamesTheArchiveTag` checks the same way.
- The rewritten doc comment names the local archive tag and not the branches, since the tag is what the test asserts.

## Merge danger

**Door:** two-way
**Blast radius:** tests
