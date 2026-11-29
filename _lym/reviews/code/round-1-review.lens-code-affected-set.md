```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads or describes it, and report anything the diff leaves wrong.

**Per change, the affected set:**

1. **New export `PushOwedTagsForTest`** (`internal/fabricengine/export_test.go:717-721`).
   - Callers: only the new row (`remoteteardown_integration_test.go:263`). Covered.
   - Rule: it sits in a `_test.go` file, which is what PATTERN-test-only-code asks. Covered.
   - Convention: its comment follows the shape of the sibling `RunRemoteTeardownForTest` at `export_test.go:711-715` ("with no lock taken", "It returns the error that stopped…"). Covered.
   - The production function it wraps is unchanged. Its production callers, `pendingteardown.go:114` and `cleanupremotewarp.go:200`, are unaffected. Covered.

2. **New row `AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError`, plus a new doc line on `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`** (`remoteteardown_integration_test.go:115, 258-271`).
   - The test's own doc comment: the diff adds line 115, but the opening line 111 still says the test "covers the detached half of a removal". The new row runs neither the child nor a removal. Partly covered.
   - The file header, `remoteteardown_integration_test.go:1-3`: it says the file "covers the teardown child running a hand-written job" and checks "what the child reads, the order of its remote steps … and what it records". The new row runs `pushOwedTagsByRule` directly, which is the path of the pending-teardown settle and the remote-warp sweep, not the child's (the child goes through `runRemoteTeardown`, `remoteteardown.go:94-123`). The diff leaves the header unchanged. Not covered (finding 1).
   - Rules: the row is under `tiergate.Require(t, 1)` and non-parallel, as the test's comment explains, so PATTERN-test-speed holds. `mustBreakOrigin` only changes a git remote URL, so it is no stand-in under PATTERN-test-stand-ins. Covered.
   - Docs: nothing in `docs/` or `pattern/` names `pushOwedTagsByRule` or the row. Covered.

3. **Rewritten doc comment of `TestRemove_UnreachableOriginFailsClosed`** (`remove_archive_integration_test.go:36-37`).
   - The test body at lines 52-66 asserts an `ErrArchiveFailed` error, both worktrees gone, and the local archive tag at the weft tip. The new comment matches all three. Covered.
   - The file header at lines 1-3 ("the fail-closed shape of an unreachable origin") is still accurate. Covered.
   - `docs/benchmarks/test-redundancy.md:1023` lists the test as "unclassifiable call", with no claim about its wording. Covered.

4. **Rule documents and commit messages.**
   - Declared PATTERN changes: none are declared, and none land. No finding.
   - Commit messages of `507ccbd61..HEAD`: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The record's "Added after Discussion (parent): No bug fixed" entry means no `Root-Cause:` trailer is owed. Both messages match their diffs. Covered.
   - Stencil wording: no stencil is changed. Not applicable.

**Findings**

1. LOW, consistency, `internal/fabricengine/remoteteardown_integration_test.go:1-3` (and line 111).
   - Summary: the file header, and the opening line of the test's doc comment, describe only the teardown child and a removal's detached half. The new row tests `pushOwedTagsByRule` alone, which the child never calls, so a reader of the header cannot tell this file holds it.
   - Evidence: header at `remoteteardown_integration_test.go:1-3`, test doc at :111, new row at :258-271; the child path at `remoteteardown.go:94-123` against the `pushOwedTagsByRule` callers at `pendingteardown.go:114` and `cleanupremotewarp.go:200`.
   - Fix: add a sentence to the file header saying it also covers the push of an earlier teardown's owed tags.

Tool calls:
- One grep over the `.md`, `.go` and `.yaml` files for the changed test name, `pushOwedTagsByRule`, `PushOwedTagsForTest` and the row names, plus PATTERN.md's teardown lines. The manifest held no search of docs, fixtures or the redundancy report for these names.
