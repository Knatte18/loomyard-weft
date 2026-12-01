```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check — did each set-premised finding's fix cover every member?

Unchecked findings: none. F8, F3 and F4 I checked by search; F1, F2, F5, F6, F7 and F9 from context.

- **LOW** — `internal/fabricengine/destructivegaps_integration_test.go:6` (F4 cut): the file header still says the file reuses `makeBareRemote` (`clone_adopt_test.go`). Its only user there, `TestCloneHub_TeardownSucceedsOnAHalfBuiltHub`, was deleted, and a grep now finds the name only on that header line.
- **LOW** — `internal/fabriccli/cleanupremove_integration_test.go`, doc comment of `TestCommand_CleanupRemoveScenario` (F4 cut): it still says the scenario runs "the cleanup, prune and remove checks over one hub". Every `remove` step was deleted from the scenario (remote-removal, half-removed, dirty-refusal, no-origin and the add that prepared it), so only cleanup and prune steps remain. The file header's mention of `remove` still holds through the pending-record test.

Sets that held:
- **F8:** no mangled `" --Verb` rows and no two-anchor wording remain. The remaining "per anchor" and "each anchor" lines are generic and still true.
- **F3:** the doc's list matches the commits after `67f6a9c60` that touch fabric paths.
- **F4:** every removed test, row and subtest I matched has a trailer line in `6a1a9781b` or `ba04bd614`. `docs/benchmarks/test-redundancy.md` still names deleted tests, but it is a generated measurement report, so I do not count it.

Tool calls:
1. Grep of the `livestate_*` tests for the mangled rows and anchor wording: the F8 files were only partly in context after the edit.
2. `git log 67f6a9c60..HEAD` limited to the fabric paths: context had only the first-parent list, not which commits touch fabric.
3. Grep for references to removed test functions: no earlier search covered the full removed set.
4. Removed rows and subtests from the diff of `6a1a9781b`: needed to compare the actual removals with the trailers.
5. Head of `test-redundancy.md`, a grep for `makeBareRemote` and one for the report's generator: context showed neither the report's nature nor the remaining uses.
