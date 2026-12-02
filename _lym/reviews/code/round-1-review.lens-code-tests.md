```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens review of the diff, listing per critical behaviour the test that pins it.

**Per critical behaviour: the test that pins it**

1. Cross-module move runs at the head of `ReconcileHubWideAt`, with `SeedDefaults` off (clone path), and creates the new module file as a sparse base: `TestReconcileHubWideAt_MovesAcrossModules`, row `ClonePathCreatesTheNewModuleFileAndStubsTheOldOne`. It checks the header, the loaded value and the stub. The same table's `DiscussionBlockMovesAndTheNewValueWins` covers new-wins.
2. Worktree and local layers, standalone base, removal of emptied files, dry run writes nothing, second run is a no-op: `TestReconcileAll_MovesAcrossModules`. Every apply row ends with a second-run snapshot check.
3. Hub `tapestry.yaml` stub, and removal under `RemoveRetiredStubs`: rows `RemoveRetiredStubsRemovesTheStub` and `RemoveRetiredStubsRemovesTheEmptiedFileInsteadOfStubbingIt`. The row `ClonePath…` pins the stub.
4. The pass's files and lines reach the hub commit, each worktree commit and the notice, and a second walk commits nothing: `TestEnsure_MovesKeysAcrossModules`. It checks the config dir is clean, the pair records are clean, the commit counts are unchanged on the second walk, and the mail lines.
5. A failed walk restores `tapestry.local.yaml` and removes the created `jacquard.local.yaml`: the failure tail of `TestEnsure_MovesKeysAcrossModules`. It breaks the `weaver` file, so the walk fails after the pass.
6. Board `run_settings` and `profiles.yaml` blocks move, and `ReinterpretJacquardBlocks` leaves out `motif`: `TestEnsure_MovesKeysAcrossModules` (profiles and `run_settings` assertions), `TestMoveSettings` (new rows) and `TestReinterpretJacquardBlocks` (new row). The `loom.discussion` leave-out is pinned by `TestReinterpretJacquardBlocks`'s existing rows; I did not check them. Order independence is not tested for a profile whose `tapestry` block still holds `loom.discussion` after the move; the existing rows may cover that.
7. Reads move old names in memory and write nothing: `TestProfilesCheckLoad` (added assertion that `profiles.yaml` is untouched) and `TestPrepareRunSettings` in battencli (rows for old keys with and without a profile).
8. Write refusals name the new full key:
   - `TestOldNamesRefusedOnWrite` covers the retired module name, `configengine.Set` with the moved-away key, `profilesModule.CheckWrite`, `CheckSettingKey` (both cases) and `PrepareRunSettings` (both cases).
   - The `ValidateLocal` row in `TestValidateLocal` covers the local layer.
   - `TestEditOne` covers the worktree editor save (refused, file restored, no sync).
   - `TestDispatchHubWideBoard` covers `copyStagedToHub`.
   - `TestDispatchSetProfiles` covers the `profiles` set.
   - `TestCommand_FromNonGitDirectory` covers `lym config tapestry`.
9. `lym config reconcile --apply` moves `loom.local.yaml`, and `--layer default --apply` removes the hub stub: two subtests of `TestConfigOverRealHub`. The second asserts only that the stub is gone and `jacquard.yaml` holds the value. It does not assert the removal is committed to the board. The code path does include the file in `written`, but no test pins that.
10. Warn on load for default and worktree layers, refuse for local (acceptance criterion for `TestLoadConfig_Loads` and `TestLoadConfig_Refuses`): none seen. The fix commit message says it aligned this test. The loomengine test diffs (021–027) were not in my context, so I cannot confirm it. This is unverified, not a finding.
11. `yamlengine.AreaLeafMoves` and `MoveBetween` semantics (null-drop, new-wins, scalar leaf, flow style, idempotence): `TestMoveBetween`.
12. `MovedAwayName` longest-prefix matching: only indirectly, through the `ValidateLocal` row and the `Set` test. No direct test, and that is acceptable.

**Findings**

- **MEDIUM, design (test).** Location: `internal/configcli/configcli_integration_test.go`, subtest "reconcile --layer default --apply moves a hub tapestry file to jacquard and removes it". Summary: it asserts only the disk state after the apply, not that the board repo commits the removal of the hub `tapestry.yaml`.
  - A removal left uncommitted would leave the board dirty and the removal unpushed.
  - Fix: assert `git status --porcelain` is clean for the config dir, as `TestEnsure_MovesKeysAcrossModules` does.
  - Evidence: that subtest checks `os.Stat` and `os.ReadFile` only.
- **MEDIUM, consistency.** Location: `internal/configreg/runsettings_test.go`, `TestProfilesCheckLoad`, row "a moved key passes, moved in memory". Summary: it replaces the base row "a moved key is refused naming the profile, the recipe and both full names".
  - It widens an assertion in a test that exists at the review base. No commit in the range carries a `Loosened-Check:` trailer (checked in the log output).
  - Evidence: `runsettings_test.go` diff lines 595–598.
- **MEDIUM, consistency.** Location: `internal/battencli/runsettings_test.go`, `TestPrepareRunSettings`, row "a moved task key seeds its new name". Summary: it replaces the base row "a moved task key is Stuck naming both full names and no way forward".
  - Same loosening, with no `Loosened-Check:` trailer.
  - Evidence: `runsettings_test.go` diff lines 59–68.
- **LOW, design (test economy).** Location: `internal/configreg/runsettings_test.go`, `TestMoveSettings`. Summary: the added rows duplicate coverage the broad walk test already has.
  - The `tapestry` block row and the `discussion`-leaf row duplicate `TestEnsure_MovesKeysAcrossModules`, which moves `run_settings` and profiles.
  - The scalar-plus-flat row and the new-wins row are the only unique cases.
  - Fix: keep those two and drop the first two rows, if the broad walk test is accepted as the cover. The cheap tier0 table is arguably the right place for the corner cases, so this is optional.
- **LOW, test economy.** Location: `internal/configsync/configsync_test.go`, `TestReconcileHubWideAt_MovesAcrossModules`. Summary: the `RemoveRetiredStubsRemovesTheStub` and `RemoveRetiredStubsRemovesTheEmptiedFileInsteadOfStubbing` rows differ only by input.
  - They could be one row asserting the stub and the emptied file both end absent.
  - Evidence: the diff at lines 374–396. Optional.

I found no test with a tautological expected value and no new assertion on stencil or doc prose. The new tests use literals for their expectations.

**Tool calls (0)**: I made none; the inherited context held everything I needed.
