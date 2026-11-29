---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/remoteteardown_integration_test.go:1
    summary: The file header and the opening line of the test's doc comment describe only the teardown child and a removal's detached half, while the new row drives pushOwedTagsByRule, which the child never calls.
    fix: "In internal/fabricengine/remoteteardown_integration_test.go, add one sentence to the file-level comment (lines 1-3) saying the file also covers the push of the archive tags an earlier teardown left owed, as the pending-teardown settle and the remote-warp sweep run it. Leave the test's doc comment at line 111 as it is: line 115 already names the owed-tag push."
---

### [LOW] File header does not name the owed-tag push the new row covers

**Location:** `internal/fabricengine/remoteteardown_integration_test.go:1-3`

**Issue:** The header says the file covers the teardown child running a hand-written job: what the child reads, the order of its remote steps under the lock, and what it records.
The new row `AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError` (lines 258-271) calls `pushOwedTagsByRule` through `PushOwedTagsForTest`.
The child takes a different path, `runRemoteTeardown` (`remoteteardown.go:94-123`), while `pushOwedTagsByRule`'s production callers are `pendingteardown.go:114` and `cleanupremotewarp.go:200`.
A reader who picks a file by its header would not look here for that function's coverage.
Line 115 of the test's doc comment does name the behaviour, so the gap is the file header alone.

## Focus verdicts

- **Doc comment of `TestRemove_UnreachableOriginFailsClosed`.** Not a defect.
  `Removal` deletes the local task branch (`internal/fabriccore/removal.go:214, 222`) and removes the sibling worktree together with its records branch (`removal.go:247`).
  The test calls `Remove` with `remote` false, so nothing is deleted on origin.
  The body asserts three things: the `ErrArchiveFailed` error, both worktrees gone, and the local archive tag at the weft tip (`remove_archive_integration_test.go:52-66`).
  It asserts nothing about branches.
  The entry's operative request is "say what the test pins", and "the branches stay" would be false of the local branches and unasserted of origin.
  The new comment states the three assertions, and the change description's reason (`summary.md:21`) holds.
- **Return path of the new row.** The row runs the `ReadFailures` loop (`remoteteardown.go:137-140`): the `ls-remote` against the missing path is a transport failure, so `runRule` records it and returns a nil error, `run.failed` stays nil, and the loop returns `fmt.Errorf("%w: %w", ErrArchiveFailed, run.readErr)`.
  That is the failed origin read the entry means.
  If that path dropped `run.readErr` or used `%v`, `errors.As` would find no `*GitError` and the `IsTransportFailure` assertion would fail.
- **`IsTransportFailure` instead of `errors.Is`.** No sentinel exists for a real `ls-remote` failure.
  `IsTransportFailure` finds the `*GitError` with `errors.As` and also checks its class (`transport.go:114-129`), which is at least as tight as the entry asks.
  The change description's reason holds.
- **Change description claims.** Every return path of `pushOwedTagsByRule` wraps the read's error with `%w`: through `archiveReadError` (`:146-152`), through `run.failed`, which is an action's error and not a read's, and through the loop.
  The claim holds for the two read paths.
  The sibling row `AnUnreachableOriginNamesTheArchiveTag` does check with `IsTransportFailure` (line 253).
  Door `two-way` and blast radius `tests` match a diff that touches only `_test.go` files.
- **Fit and economy.** No existing test pins this chain.
  `AnUnreachableOriginNamesTheArchiveTag` drives `runRemoteTeardown`, a different return site, and `fabriccore`'s `OwedPushesAloneEndOnUnreadableOriginTags` pins the rule's answer, not the engine's error.
  Placing the row under the child test is acceptable: the child's rule runs `OwedTagPushes` first, and line 115 states the row.
  The one gap is the file header, F1.
  `PushOwedTagsForTest` follows the shape of `RunRemoteTeardownForTest` in `export_test.go`.

## Rejected

- None.
