```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F2–F4 change set.

no findings

- **F4** (`internal/tenting/hostgit.go`, `HostGitStartRefusal`): I ran the missing-layer input through the changed branch. The format verbs still match `configDir`, `layer`, the approve line and `cause`, and `%w` still wraps the cause. The other branch and the signature are unchanged, so both `fabricengine` callers still hold. No test asserts the removed wording.
- **F3** (`internal/tenting/hostgit_test.go`): the test was deleted and no test was added. The `errors` import went with it, and the `tenting` gate run compiled and passed.
- **F2** (`pattern/PATTERN-tent-git-writes.md`): this is a documentation change with no code path. The net diff removes only the two retry lines.

Tool calls:
- One `grep` over `*_test.go` for the refusal's old and remaining wording, because my context held only the `tenting` test file.
