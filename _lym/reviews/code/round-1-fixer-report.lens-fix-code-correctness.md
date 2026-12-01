```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix's changed code and tests through the code-correctness lens. I found no wrong result, no broken caller and no added test that passes with its defect in place. I did find stale text the change set left behind:

1. **LOW**, `internal/fabricengine/pull_integration_test.go`, the subtest "A marker change on either side stops the pull before warp or the weft moves". The F4 cut removed the `BothSidesChangeItDifferently` row, and the one remaining row (`OriginChangesTheMarkerAndTheWeftHasNoLocalCommit`) changes the marker on origin only, so "either side" is false.
2. **LOW**, `internal/fabriccli/cleanupremove_integration_test.go`, the doc comment of `TestCommand_CleanupRemoveScenario`. It still says the scenario "runs the cleanup, prune and remove checks", but every `remove` step was cut; only cleanup and prune steps remain.
3. **LOW**, `internal/fabricengine/destructivegaps_integration_test.go:6`. The header says the file reuses `makeBareRemote`, whose only use was in the removed `TestCloneHub_TeardownSucceedsOnAHalfBuiltHub`; a grep finds only the header line.
4. **LOW**, `internal/fabricengine/anchorchange.go`, the rewritten comment "No action before the undo failed, so the cause is the upstream read's: …". By my count it is 121 characters, over the 120 limit.
5. **LOW**, `internal/fabricengine/anchorchange_integration_test.go`, the added `t.Run("A re-run of an integration with no upstream to read …")`. It calls no `t.Parallel()` and gives no reason, while its sibling subtests do.

Traced and sound:
- **F1:** the order of reads, the commit pathspec order, the message bytes and the plain errors are unchanged.
- **F2:** the undo-failure subtest fails without the `undoing` flag.
- **F9:** the recovery and settle paths keep their previous `LymErr` precedence, and only the backward move reads `NewLymErr`.
- **fabrickit:** the trimmed `Build` still isolates every map a remaining setter writes.

Tool calls:
- `grep` for the pull test's table and for `makeBareRemote` in `destructivegaps_integration_test.go`: my context held only slices around the cut rows.
- `sed`/`grep` of the comments over the trimmed pull and drop-local tables: those lines were not in my context.
