Fixed both failure groups in the report. `lym gate test --gate darn-write` now passes: tier1 failed 0, guard tier0 failed 0.

- `TestBuildSettings_MatchesGolden`: the golden file lacked the `includeGitInstructions` key that the settings document now writes.
  I regenerated `internal/shuttleengine/claudeengine/testdata/settings-golden.json` with the test's own `-update` flag.
- The `TestWire_LanguageSkills` and `TestWire_DarnRecipe` subtests: the darn writer's table now reads the run entry's labels through the hub's board, and the shared hub fixture had no board config.
  `hubLocation` in `internal/loomcli/hubfixture_helper_test.go` now writes the board config template.
  No assertion changed.

Nothing was left unfixed, and the worktree is clean.
I did not run `lym loom lint-comments`; the gate run said it lints no comments.
