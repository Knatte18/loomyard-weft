```yaml
lens: fix-affected-set
outcome: reported
```

No findings by severity, but one set member is left unchecked.

Task: check that the F1 and F2 fixes cover every hand-written config stand-in under the same premise.

- **F2 (LOW at most), unchecked:** `internal/shuttleparity/seats_test.go:114-118` still writes three layers as YAML literals: the Codex worktree layer, the Codex local layer and `claude.yaml`.
  - These are the same files and keys F2 asked to move onto `configengine.Set` in the `shuttlecli` test: `sandbox_mode`, `writable_roots`, `home`, `operator_home` and `session_scope.enabled`.
  - The Codex and Claude layers are not new in the review diff, and the review names only `gateLayerRefusing`, so the fixer's scope was defensible.
  - The fix leaves the two fixtures inconsistent: the new `shuttlecli` test uses `Set`, while the parity fixture hand-writes the same layers.
  - The board `codex` layer (`seats_test.go:117`) and `language` (`seats_test.go:118`) are hand-written too.
  - I am not rating this MEDIUM: the rubric excludes work the review never asked for that the fix did not make worse.
  - `skill_roots` also appears in the parity fixture's Codex layer, so moving it onto `Set` needs a pair for that key too.
- **F1:** the only string edit of a module template was `gateLayerRefusing`, and it is gone. No other `strings.Replace` on a `ConfigTemplate()` appears in the changed test files.
- **F3:** `refuseRawRowNames` has one call site, and it now has the empty-result `Fatalf`.
- **F4:** the doc comment is the only site that makes the claim about the probe.

I created no throwaway repositories.

Tool calls: 1
- `grep` for `configengine.ConfigFile(` and `LocalFile(` in the `shuttleparity` and `shuttlecli` tests, plus `git diff --stat` of the test files against the base commit. My context lacked the sibling files' current content and the changed-file list.
