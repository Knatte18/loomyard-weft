```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the Rust preset diff, which changes one YAML data entry and one test row and no Go function.

**List: branch, case run, result**

1. `parsePreset` (`internal/langtable/preset.go`), given the rust row's new third module `language: {skills: [scribe:rust-code, scribe:rust-testing]}`.
   - The module name is non-empty, the value is a mapping with one key, and neither `gate` nor `lenses` repeats `language`. It is appended third. Correct.
2. `parsePresetSetting`, sequence branch.
   - `scribe:rust-code` has no space after its colon, so YAML reads a plain string and not a mapping. `toFlow` and `Marshal` give `[scribe:rust-code, scribe:rust-testing]`. Correct, the same shape as the python and typescript rows.
3. `applyPreset`, success with `rust`.
   - Every module is looked up and passes the guard before any write. Three writes and three commits follow, and `written` is `[gate, lenses, language]`. This matches the row's `wantCommits: 3` and `wantWritten`. Correct.
4. `applyPreset`, guard refuses `language`.
   - The guard loop runs over all modules before the write loop, so gate and lenses stay unwritten. Correct; the new module adds no partial state.
5. `applyPreset`, the `language` write or commit fails after gate and lenses landed.
   - It returns an error naming the `language` config, with `written: [gate, lenses]` and the rerun as the way forward. A rerun writes every key anew. Correct.
6. `applyPreset`, a hub that already holds `language.skills`, empty or set.
   - The value is replaced, as the preset section of `docs/rust-hub.md` states. `rename_tools` and `rename_checks` are not named and stay as they were. Correct.
7. `runPreset`, the loop over `written`.
   - `module.Keys()` gives `[skills]` for the new module, passed to `refreshBoardAfterWrite` as for the two sibling presets. Correct.
8. `TestApplyPreset`, rust row.
   - `wantTier0` is set, so the check reaches `languageconfig.Load` and compares the two skills exactly. Before the change `wantSkills` was nil, so the old row would fail on the new data. The row does pin the change. Correct.
9. Skill names at load.
   - `rust-code` and `rust-testing` both exist in the installed scribe 1.1.0 plugin, with matching `name:` fields. Correct.

**Findings:** none.

I traced these cases by reading; I did not run the test.

**Tool calls:** none.
