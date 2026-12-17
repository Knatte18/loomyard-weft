```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 and F2 change set agrees with its surroundings (fix-code-consistency).

Findings whose set I left unchecked: none.

no findings

- F1: `StrayLymDirs` with fields is built only in `internal/shuttleengine/config.go` and in `sampleStray`, and both now fill `DirNames`. The `shellguard` import allowlist and `doc.go` agree with `PATTERN-leaf-packages` again. `strayLymDirNames` no longer appears in `internal/shellguard`.
- F2: the searches showed no remaining "still exists in the worktree" wording in the description, and `docs/overview.md` agrees with the landing check.
- The literal `"_lym", ".lym"` in `sampleStray` is not a finding, since the package's integration test already spells these paths literally.
- Outside my lens: the gate summary shows only guard tests at tier1. If `TestRows_PatternsDenyAndAllow` in `rows_integration_test.go` is not tier0, the target run did not exercise the row's deny and allow cases after the `DirNames` change.

Calls made:
- grep for constructors, `strayLymDirNames` and `lymdirs` in `shellguard`, `config.go` and `pattern`: my context did not show the whole set.
- grep for stale worktree wording and root-directory descriptions in the description, docs and code: my context lacked the sibling descriptions.
- grep of the `lymdirs` naming rule in `pattern/PATTERN-lym-files.md`: my context lacked its text and scope.

No throwaway repository was created.
