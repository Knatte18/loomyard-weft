# fabricengine: close two test gaps in remote teardown

This changes tests and test comments only.
Production behaviour is unchanged.

- The doc comment of `TestRemove_UnreachableOriginFailsClosed` said that `Remove` leaves both worktrees and both branches
  in place, while the test asserts that the worktrees are gone.
  It now states what the test asserts: `Remove` errors, removes both worktrees,
  and keeps the weft tip under its local archive tag.
- No test pinned that `pushOwedTagsByRule` keeps the transport error chain when reading origin fails.
  A new row, `AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError`
  under `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`,
  leaves a local archive tag owed, breaks origin,
  and asserts that the returned error wraps both `ErrArchiveFailed` and the git transport failure.

## Design notes

- The row checks the transport failure with `gitexec.IsTransportFailure` rather than `errors.Is`,
  because the failure is a `*gitexec.GitError` classified by its content, not a sentinel value.
- The row reaches the unexported function through a new `PushOwedTagsForTest` in `export_test.go`,
  which calls it with no lock taken.
- The new row passes against the code as it was before this change.
  It pins existing wrapping and does not accompany a bug fix.

## Merge danger

**Door:** two-way
**Blast radius:** tests
