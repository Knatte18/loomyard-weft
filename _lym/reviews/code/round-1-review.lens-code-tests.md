```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, I name the test that would fail if it broke, and I flag narrow or tautological tests.

**Critical behaviours and the test that pins each**

1. **`SettingsMover.Move` gives the same result as the old `MoveSettings`.** This covers the cross-module leaf moves, the null and new-set drops, moves below a prefix, and keys outside the moves being kept. Pinned by `TestMoveSettings`, whose rows are unchanged (internal/configreg/runsettings_test.go:437-522); its `MoveSettings` now goes through `NewSettingsMover().Move`.
2. **The second probe after the cross-module step.** A module that step brings into the object must still get its own moves. Pinned by the `TestMoveSettings` row "a scalar discussion and a flat discussion name land nested in motif" (runsettings_test.go, which expects the `motif.discussion_max_bounces → motif.discussion.max_bounces` line). If the skip rule judged the pre-move object, that line would be missing and the row would fail.
3. **The probe walks the prefix by whole keys, for a profile name holding a dot.** This broke in commit 4640e67c3 and was fixed in 44adc8d81. Pinned by the row "a profile whose name holds a dot moves" (internal/configsync/configsync_test.go:979-983), which calls `decideHubBaseFile` on `v1.2:` and asserts `v1.2.tapestry.loom.code.max_bounces == 3`.
4. **A move failure inside a block names the block.** Pinned by the failure-naming test (configsync_test.go:2088, `"solid.tapestry: move the old keys of loom"`).
5. **The seed, follow, move, prune and recipe-drop rules of `decideHubBaseFile`.** Pinned by the four converted tables (`TestDecideHubBaseFile_SeedsFromHubPrimeOrTemplate`, `_SeedOnlyFileFollowsItsTemplate`, `_ProfilesStillLoadAfterARecipesBlocksDrop`, `_PrunesUnknownKeysOnlyWhenAsked`). Their rows feed `in.prime` the raw prime bytes. Every prime row is non-empty and parses (configsync_test.go:505-691), so no row diverges from what `primeConfig` would return.
6. **Idempotence of a second apply.** The decision tables check it by running a second decision over `appliedHubBase(in, outcome)`. That helper reproduces the files as the shell leaves them: the file bytes if written, the template base if written, and no prime for a present file. The shell's own second apply is pinned by `TestReconcileHubWideAt_WritesOnlyOnApply` (diff 005, lines 291-303 of the piece), which compares file snapshots.
7. **The shell writes nothing on a dry run, writes exactly the decided bytes on an apply, and leaves an absent repo default absent.** Pinned by `TestReconcileHubWideAt_WritesOnlyOnApply`, through the dry-run snapshot equality, the exact `wantFiles` bytes for board, loom, profiles and the template base, and the absent check on beam.
8. **An unreadable template base fails both runs, names the base, and leaves the hub file untouched.** Pinned by the subtest "an unreadable template base fails naming the base" (diff 005, lines 306-325 of the piece).
9. **A lens file under a `lens_set` loads the same after an apply.** Pinned by `TestReconcileHubWideAt_WritesOnlyOnApply`, through the `lensesAfter` / `lensesBefore` `DeepEqual` check.

**Findings**

- **LOW · design · `internal/configsync/configsync_test.go` (`TestReconcileHubWideAt_WritesOnlyOnApply`, the `wantFiles` map).** The expected bytes of the profiles file and its template base come from production helpers: `runprofile.ConfigTemplate()` and `templateBaseContent(profiles)`. These are the same helpers the decision calls to produce what it writes, so this assertion is tautological about content. Evidence: diff 005, lines 272-273 of the piece, against hubbase.go `templateBaseContent(m)` and `m.Template()`. Nothing pins the template base's header independently either, since `currentBase` at configsync_test.go:955 is built the same way. The subtest's purpose is that the shell writes the decided bytes, so the fix is narrow: take the header from a literal, or compare against `outcome`-independent bytes, such as the header text written out.

No narrow-test finding: the new shell test is one test with two subtests and replaces the removed per-row dry-run and refusal checks. No critical behaviour lacks a pinning test.

Tool calls:
1. grep of the configsync and configreg tests for a dotted profile name: my context did not show whether any test pinned the whole-key prefix walk.
2. Read of configsync_test.go lines 950-994: to confirm the dotted-name row asserts the moved value through `decideHubBaseFile`.

I created no throwaway repositories.
