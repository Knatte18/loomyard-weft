```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced every change in the diff to the amended board entry's goal points and its `Added after Discussion` entry.

**Per decision:**
- **G1, the doc comment of `TestRemove_UnreachableOriginFailsClosed`** ("say what the test pins: the worktrees are removed and the branches stay"). C1 builds it.
- **G2, the error chain of `pushOwedTagsByRule`** (a test row whose origin read fails with a transport error, asserting with `errors.Is` that the returned error still wraps it). C2 builds it, with C3 and C4.
- **A1, "No bug fixed" (parent, 2026-11-29)** (test gaps only, no production change, the row passes on the merge base). Every change builds it: the diff touches only `_test.go` files (diff `001-internal-fabricengine.diff`), and no production file changes.

**Per change:**
- **C1** (`internal/fabricengine/remove_archive_integration_test.go:37`, the rewritten doc comment) traces to G1.
- **C2** (`internal/fabricengine/remoteteardown_integration_test.go:258-271`, row `AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError`) traces to G2.
- **C3** (`internal/fabricengine/export_test.go:717-721`, `PushOwedTagsForTest`) is forced by C2. `pushOwedTagsByRule` is unexported, and the external test package reaches it only through `export_test.go` (`pattern/PATTERN-test-only-code.md:12-13`).
- **C4** (`internal/fabricengine/remoteteardown_integration_test.go:115`, the line added to the parent test's doc comment) is forced by C2, since the comment states what the parent test's rows cover.

None of the changes traces to no decision. No commit in the range carries a `Pattern-Departure:` trailer (`git log 507ccbd61..HEAD`), and none is needed.

**Departures from the entry's literal wording.** My verdict on both is that they are not defects, so I raise no finding for either.
- **G1, "the branches stay."** C1 says the weft tip is kept under its local archive tag, not that the branches stay. On the local side, `Removal` deletes the task branch (`internal/fabriccore/removal.go:214`, `:222`) and removes the sibling worktree with its records branch (`removal.go:247`). The test body asserts the removed worktrees and the local archive tag (`remove_archive_integration_test.go:56-66`) and nothing about branches. "The branches stay" would therefore be false of the local branches and unasserted of origin. C1 meets the entry's operative request, "say what the test pins", and the change description gives the reason (`_lym/landing/summary.md:21`).
- **G2, "assert with `errors.Is`."** The row asserts `errors.Is(err, ErrArchiveFailed)` and `gitexec.IsTransportFailure(err)` (`remoteteardown_integration_test.go:265-270`). The read's error is a `*gitexec.GitError` from a real `ls-remote`, so no sentinel exists to compare. `IsTransportFailure` finds it with `errors.As` and also checks that it is a transport failure (`internal/gitexec/transport.go:114-129`), so it pins the chain at least as tightly as the entry asks. The change description gives this reason (`summary.md:20`).

**Findings:** none.

**Tool calls:** none. My inherited context already held everything this lens needed.
