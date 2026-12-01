```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens, listing each behaviour the diff adds or changes and the test that pins it, or none.

**Per behaviour, the test that pins it**

- D2, the board-chain build, covering a task under a plain project under a beam, a task with no worktree, a done beam not here marked absent, a project loop, a moved task, a dangling link, a slug the board lacks, and an empty slug: `TestTaskSettingChain` (hubgeom tier1), table rows.
- D2, a moved task keeps its `ParentOf` parent: `TestTaskSettingChain/MovedTaskKeepsItsRecordedParent`.
- D2, a beam not on this machine is passed over for `beam.autonomy` and stops `beam.account` naming the beam: `TestTaskSettingChain/BeamNotOnThisMachineIsPassedOverForAutonomyAndStopsTheAccount`, and the absent-beam rows of `TestLookupTaskSettings_BoardEntryPlaces` and `TestLookupAccount`.
- D2, an unreadable board names the slug: `TestTaskSettingChain_Errors/AnUnreadableBoardNamesTheSlug`.
- D2, where the lookup reads each place: `TestLookupTaskSettings_BoardEntryPlaces` (dobbyengine tier0). Its rows cover a plain project's `run_settings` reaching a member, a nearer place winning, a worktree file beating the entry, `plan_ahead` read from an entry with no worktree, a moved task, a beam's entry values never read, and an entry value the key does not take refused naming the entry.
- D2, `beam.account` from an entry's account field while the entry's files are skipped: `TestLookupAccount` rows.
- D2, `LookupPlanAhead` losing its `run_settings` argument: the template default `on` stays pinned by `TestDobbyTasks_PlanAhead/AJacquardTaskStartsAheadOfAJacquardDependencyAtWebster` (`battencli/dobbyreading_test.go`), so the dropped rows loosen nothing.
- D2, a plain project's `run_settings` accepted, other keys and modules refused, account refused, a beam project refused: `stepProjectRunSettings` in boardcli `TestCLI`. That test runs at tier1, and the acceptance criterion asks for a tier0 boardcli test (finding 5).
- D2, `EngineWorktree`'s beam override of `Places[0].Entry`: `TestEngineWorktree/BeamMarkedThroughTheOriginRecord`, which would read the prime's 2 instead of 3 without the override.
- D5, where the create row resolves (fresh, then keep, none after a failed add, a refusal fails the create): `TestWire_CreateWorktreeResolvesTheNewWorktreesAccount`.
- D5, the real resolution (missing directory, fixed row `1` on `1`, a rebuild keeping its row, a reused slug over a stale row, an unregistered number): `TestResolveWorktreeAccount_WritesOrRefusesTheRow`.
- D5, `ResolveWorktreeAccount` dropping the slug's row before a fresh resolution: none (finding 3).
- D5, an adopt stopping on a refused resolution, at both the pairs site and the takeover site: none (finding 1).
- D5, `pairteardown.dropAccountRow` on `RemovePair`: none (finding 2).
- D11, the README task line, the plain project's facts line, and the root's Account column: `TestRenderToDisk_ShowsTheAccounts`.
- D11, a beam's Account cell in BeamModes, set and unread: `TestBeamModes` and `TestBeamModes_AFailedReadCostsItsOwnValue` cover only the template `default`. The absent-beam branch in `readBeamSetting` that marks the cell unread has no test (finding 6).
- D11, the text of the `--text` cell: `TestListedAccount_Text`.
- D11, how `resolveListedAccount` decides the cell (inherited marking, the row account when it differs or says auto, a non-task showing no row, the root mapping, the beam stop): none (finding 4).
- `HeldAccount` (claudeengine), including an unusable row counting as none: none (part of finding 4).
- The `RenderCompact` account column and its omission when nil: none. This is human-read listing layout, which the testing rules exempt, so it is no finding.

**Findings**

1. **MEDIUM**, design, `internal/adoptcli/adopt_test.go:155-159`. No test reaches the adopt's new refusal when `ResolveAccount` fails. The fake always returns nil, so nothing pins either of these:
   - The pairs site stops with "fix what the refusal names" (`foreground.go:128-130`).
   - The takeover site stops before `TakeOver` (`foreground.go:333-335`).

   The record's Constraints require every D5 refusal to name its way forward with a test that reaches it, and the focus names "the adopt refusal" as a case to check. Evidence: `adopt_test.go:157`, `foreground.go:128` and `333`.
2. **MEDIUM**, design, `internal/pairteardown/teardown.go:543-560`. `dropAccountRow` has no test. A grep of `internal/pairteardown/*_test.go` for `DropAccount`, `dropAccountRow` and `ClaudeAccountsDir` finds nothing. D5 delivers "the pair's teardown drops its row", and the focus names "the teardown row drop".
3. **MEDIUM**, design, `internal/battencli/accountpick.go:32-36`. No test pins the drop of the slug's old row before a fresh resolution. In `TestResolveWorktreeAccount_WritesOrRefusesTheRow` the `acct-reused` case succeeds, so `rowFresh` overwrites the stale row with or without the `DropAccount` call. The drop matters only when the fresh resolution refuses: the summary's design decision says no stale row is then left for the resumed `keepRow=true` row to keep, and no case covers that order. Evidence: `accountpick_integration_test.go:259-269`, `claudeengine/accountrow.go:98-104`.
4. **MEDIUM**, design, `internal/boardcli/accountlisting.go:72-120`. `resolveListedAccount` and `HeldAccount` have no test. Nothing checks these rules:
   - Inherited is `source != 0`, which marks a template value as inherited.
   - The row account is shown only when `held.Account != value` or the row says auto.
   - A non-task shows no row account.
   - `RootSubject` maps to the prime alone.
   - An absent beam becomes `UnresolvedBeam`.
   - An unusable row counts as none.

   `TestListedAccount_Text` feeds ready-made structs to `Text()`, so the D11 criterion "--text … shows the row's account for a fixed entry changed after its row was written" is pinned only at the text layer, never at the decision. Evidence: `listedaccount_test.go:21-27`, `accountlisting.go:88-98`, `claudeengine/accountkeeper.go:43-56`.
5. **LOW**, consistency, `internal/boardcli/projectsettings_test.go:236`. The acceptance criterion asks for "a tier0 boardcli test" of a plain project's `run_settings`. The step runs inside the tier1 `TestCLI` fixture, which the summary's design decisions explain. No tier0 boardengine test covers `checkProjectRunSettings` either: the grep of `boardengine/*_test.go` for project `run_settings` is empty.
6. **LOW**, design, `internal/hubgeom/beammodes.go:196-200`. The new branch in `readBeamSetting` has no test: a `beam.account` read that reaches an absent beam is marked unread at Info rather than Warn. The BeamModes integration tests expect only the template `default` for Account (`beammodes_integration_test.go:109-198`).

**Tool calls**

1. Grep of the adoptcli, pairteardown, boardcli and hubgeom tests for `ResolveAccount`, `DropAccount`, `HeldAccount`, the listing and `EngineWorktree`: my context did not hold the test files.
2. Read of `TestEngineWorktree` and the adopt account rows, plus a grep for `RenderCompact` tests: needed to see whether the beam override and the adopt refusal are pinned.
3. Grep for `RenderCompact` test callers and for boardengine project `run_settings` tests: to confirm the listing and the project check have no tier0 coverage.
4. Read of the template subtest in `dobbyengine/tasksetting_test.go`: to judge whether the dropped `plan_ahead` rows loosened a check.
5. Read of the battencli `TestDobbyTasks_PlanAhead` rows: to confirm the template default `on` is still pinned there.

I created no throwaway repositories.
