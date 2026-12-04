```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, checking that each critical behaviour the diff adds or fixes has a test that pins it, and looking for narrow tests a broad test could hold.

**Critical behaviours and the tests that pin them**
- **Refusal of a run agent's whole tmux-tier call under the `go` scoper.** This guards the memory and stray-process reasons. `TestTmuxTierRefusal` pins it (`internal/gatecli/cli_test.go`, the `wantRefusal` const and its refusal rows).
- **The same refusal for a call with `--host farm`.** `TestTmuxTierRefusal` pins it in its new row `all_scope_of_the_tier_on_the_farm` (`internal/gatecli/cli_test.go`, diff hunk at line 50).
  `tmuxTierRefusal` never reads `request.host` (`internal/gatecli/run.go:397-406`), so today this row passes for the same reason as `all_scope_of_the_tier`. Its job is to fail if a later change opens the farm path, which is the board entry's open choice. It is a row in the existing table test, not a test of its own.
- **The refusal's new way-forward text.** This is message prose with no critical-break consequence. `TestTmuxTierRefusal` asserts it through the exact `wantRefusal` string, which existed before the diff.
- **The `gatecli` `doc.go` passage, the `decision add` help, `orch-role.md` and the `loom-rubric-code-review.md` bullet.** These are static prose and exempt.

**Narrow tests a broad test could hold**
None. The diff adds one row to the existing table-driven `TestTmuxTierRefusal` and adds no new test function.

**Findings**
None.

**Tool calls**
None. My inherited context already held the diff pieces and `run.go`'s `tmuxTierRefusal`, `runsTmuxTier` and `namesPackage`.

**Throwaway repositories**
None created.
