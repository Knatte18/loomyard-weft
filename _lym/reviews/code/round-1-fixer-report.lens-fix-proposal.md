```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer applied as written (F1 in part, F2, F4, F5, F6).

**LOW — `internal/fabricengine/doc.go:752`, the F4 replacement line.**
- The line is `// A real-repository test here pins a git effect, a flow, a guard, a lock or an interleaving, never a rule a core row decides.`
- The text after `//` is about 123 characters, over the 120-character limit in the prose skill.
- A semantic break at the comma before "never" would keep it under the limit.
- The reviewer's proposed text was copied verbatim, so the overlong line comes from the proposal.
- Evidence: `grep -n` shows the whole line at 130 characters, including the `752:` prefix.

**LOW — `pattern/PATTERN-single-repo-hub.md:15`, the F2 replacement.**
- The line now reads "`fabriccore`'s `TestPrimaryWeftBranch` and `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable` hold it over both layouts."
- The `fabriccore`'s possessive reads as covering both tests.
- Only `TestPrimaryWeftBranch` lives in `internal/fabriccore/cleanup_test.go:17`.
- `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable` is an engine test, in `internal/fabricengine/cleanup_primary_integration_test.go:27`.
- A reader would look for both tests in the core package.
- Naming each test's package fixes it.

I found no case where F5's `RequireFloor(t, total, 1, ...)` or the F6 wording is wrong.

I also checked F1's restores and the `warpSHAs[0]+"^"` substitute for `initWarpSHA`, and found no defect. The Pull test already passes against the real code and fails under the mutation.

Tool calls made (1):
1. `grep` for the three test names, plus a length check of `doc.go:751`. My context did not show where `TestPrimaryWeftBranch` and `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable` live, and it had no line lengths for the changed doc line.
