```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, name the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. `pushOwedTagsByRule` keeps the `ErrArchiveFailed` wrap when its origin read fails with a transport failure (the read-failures loop in `internal/fabricengine/remoteteardown.go`). This is already in the code at the merge base and the diff adds the pin. Pinned by `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock/AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError`, through `errors.Is(err, fabricengine.ErrArchiveFailed)` at `remoteteardown_integration_test.go:265`.
   - I traced the row's data. `newChildFixture` builds a job of kind remove with `DeleteTaskOnOrigin` false, so only the records store is owed.
   - The planted tag is `archive/<slug>/<weftRoot HEAD>`. The rule's own tag uses `f.tip`, a commit on the sibling's weft branch, so the planted tag differs from it and stays owed (`teardownchild.go:123-124`).
   - `readLocalSide` finds an origin URL configured, so it records `LocalTags` and `OwedTagPushes` asks for `FieldArchiveTags`. `readOriginTags`' ls-remote then fails against the missing path, which `IsTransportFailure` counts as transport (`transport.go:100`).
   - `recordTransportFailures` records it as a read failure, so `runRule` returns a nil error, `teardownStopped` ends the rule, and the loop at `remoteteardown.go:137-140` returns.
   - If the tag were not owed, the function would return nil and the row would fail. It cannot pass vacuously.
2. On the same path, the read's own error stays in the chain (`%w` on `run.readErr`). Pinned by the same row through `gitexec.IsTransportFailure(err)` at `remoteteardown_integration_test.go:268`. That check needs a `*gitexec.GitError` for ls-remote in the chain (`transport.go:115-121`), so replacing `%w` with `%v`, or dropping `run.readErr`, fails it.
3. `PushOwedTagsForTest` (`export_test.go:717-721`) is test support with no behaviour of its own. The row above exercises it.
4. The doc comment of `TestRemove_UnreachableOriginFailsClosed` (`remove_archive_integration_test.go:36-37`) and the added line in the doc comment of `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock` (`remoteteardown_integration_test.go:115`) are static prose, so they are exempt.

**Findings**

None.

The two other return paths of `pushOwedTagsByRule` are `archiveReadError` on a non-transport read error (`remoteteardown.go:131-132`) and `run.failed` on a failed tag push (`:134-135`). No new row pins their chains. The board entry asks only about an origin read that fails with a transport error, so neither is a coverage gap of this diff.

Tool calls: none.
