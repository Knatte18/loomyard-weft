```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's goal points, then checked each goal point for the changes that build it.

**Decisions.** The record has no `## Decisions` headings and no `Added after Discussion` entries. The goal points are:
- F1, F4, F7, F9, F13, F14, F15.
- F5 in part: the fixture exercises no `refuse_raw` row.
- F8 in part: Claude's instruction-source keys are tested only at the repository root.

**Per change:**
1. `internal/shuttleengine/manifest.go` adds the shared key constants. The `claudeengine/manifest.go` and `codexengine/manifest.go` key edits use them. Traces to F1.
2. `shuttleparity.MissingItemWayForward` in `prepare.go`, the `shuttlecli/manifest.go` refusal built on it, and the `seats_test.go`/`producers_test.go` messages. Traces to F4.
3. `cmd/lym/passagereader.go` `standingFromHeddle`, plus its test. Traces to F9. The idea names `internal/shuttleengine*`/`internal/shuttleparity` only, but it says to fix "as the review's finding text describes". F9's fix text puts the change in the `cmd/lym` passage reader.
4. `shuttlecli/manifest.go` `manifestEngines`, plus `manifest_test.go` `TestManifestEngines_CodexPrepareRunsNoHookOrProbe`. Traces to F7, whose fix text names `shuttlecli`. The `testmain_test.go` `codexengine.LymBinary` stand-in is forced by the new Codex Prepare in that package.
5. `seats_test.go` `fixtureRefuseRaw`, `gateLayerRefusing`, the gate layer in the fixture, and the `refuseRawRowNames` check. Traces to F5 (the `refuse_raw` part).
6. `seats_test.go` `comparedChannels` and the referenceChannels check. Traces to F13.
7. `seats_test.go` burler assistant/fanned-fork checks. Traces to F14. `seats.go` `fannedBurlerPrefix` is forced by F14's check, which names the prefix, and by the named-constant rule.
8. Commit 7e5387c2a moves `claudeDir` to `base/.claude`. This is forced by F13. A default-account Claude launch unsets `CLAUDE_CONFIG_DIR` and reads `~/.claude` (`internal/shuttleengine/claudeengine/accountenv.go`, `accountLaunch`), so without the move Claude's manifests would miss the plugin-context and skill channels that the F13 check asks for. It changes no assertion.
9. `claudeengine/manifest_test.go` row `SubFolderAnchorKeysEachInstructionFileFromTheRepositoryRoot`. Traces to F8. The no-repository half the review asked for already exists as `AnchorWithNoRepositoryKeysItsInstructionFileAsCLAUDEmd` (`manifest_test.go:230`), which matches the record's "in part".
10. `shuttleengine/run_test.go` row `AFailedStrandRegistrationLeavesNoCopy`. Traces to F15.
11. Commits bc95bb079 and 5c1d0c002 only re-break comments in files the traced changes touch. Forced by those changes.

**Per decision:**
- F1: change 1
- F4: change 2
- F5 (part): change 5
- F7: change 4
- F8 (part): change 9
- F9: change 3
- F13: changes 6 and 8
- F14: change 7
- F15: change 10

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none. Everything came from the inherited context.
