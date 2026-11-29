## Goal

```markdown
## Doc comment of TestRemove_UnreachableOriginFailsClosed

### Seen

After `fabric-core-teardown` (2f6e79a6b), the doc comment of `TestRemove_UnreachableOriginFailsClosed`
(`internal/fabricengine/remove_archive_integration_test.go`) says both worktrees and branches stay,
while the test body asserts the worktrees are gone. The board tidy of 2026-11-29 08:49Z checked this on main.

### Idea

Rewrite the doc comment to say what the test pins: the worktrees are removed and the branches stay when origin cannot be reached.

## Error chain of pushOwedTagsByRule

### Seen

The change description of `fabric-core-teardown` (2f6e79a6b) says no test asserts that the error `pushOwedTagsByRule`
(`internal/fabricengine/remoteteardown.go`) returns for a failed origin read keeps its transport error chain.

### Idea

Add a test row whose origin read fails with a transport error and assert with `errors.Is` that the returned error still wraps it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-29): No bug fixed

Decision: This task closes test gaps only: part 1 corrects the doc comment of TestRemove_UnreachableOriginFailsClosed, and part 2 pins behaviour the merge base already has (pushOwedTagsByRule in internal/fabricengine/remoteteardown.go wraps every origin-read failure with %w). The new test row passes on the merge base by design, so the red-first check does not apply.

Rationale: The entry bundles test gaps found in review of remote teardown; no fault in production code was reported, and the writer confirmed the wrapping on the merge base.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
