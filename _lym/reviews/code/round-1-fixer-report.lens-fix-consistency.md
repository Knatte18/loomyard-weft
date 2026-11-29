```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the F1–F4 change set against its surroundings.

1. **LOW**: `_lym/landing/summary.md:20`, the `internal/tierlint` bullet, which F3 left unchanged.
   - It still says "It skips deleted files and anything under a `testdata` directory".
   - `underSkippedDir` and `internal/tierlint/doc.go` now also skip `.git`, `_lym`, `.lym`, `_mill`, `.scratch`, `.wiki` and `_raddle`.
2. **LOW**: `_lym/landing/summary.md:55-58`, the test list, whose twins F3 and F4 changed.
   - The `TestLint_ChangedTestFiles` entry lists a `testdata` fixture and a non-test file, but not the new `_lym/fixture_test.go` fixture.
   - The `TestLintTiersCmd_OverARepository` entry says it pins the exit code and findings envelope "with and without `--base`", but not the new error envelope for an unreadable base.
3. **LOW**: the doc comment of `TestLintTiersCmd_OverARepository`, `internal/loomcli/linttiers_integration_test.go`.
   - It says the test "walks one repository through an uncommitted break, its commit and a base commit".
   - F4 added a fourth step, a base git cannot read, which the comment does not name.

If the summary is edited, `lym loom validate-description` has to run after the last edit.

The other siblings I checked still agree: `docs/overview.md`'s `lint-tiers` paragraph, `PATTERN-test-speed`'s enforcement sentence and the verb's help never listed the skipped directories. The moved sentence in `PATTERN-gate-slot` is back under the `pattern` bullet.

Tool calls:
- `git grep` with an exclude pathspec: failed, no output. I needed sibling mentions of the lint, which my context lacked.
- `git grep` for `tierlint`, `lint-tiers`, `underTestdata` and `TestTierTags`: found the sibling sites, which my context did not list.
- `sed` and `grep` over `docs/overview.md`, `pattern/PATTERN-test-speed.md` and `_lym/landing/summary.md`: read their text on the lint, which my context lacked.
