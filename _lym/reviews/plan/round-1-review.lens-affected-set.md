```yaml
lens: affected-set
outcome: reported
```

**Per change: the set found and the cards that cover it**

1. Card 2 — no builder means a regeneration writes no workspace file. Readers/asserters of the written file: fabricengine `TestRegenerateHubWorkspace`, `TestVerbsRegenerateHubWorkspace` (card 2); `TestRemove_Snapshot`, `TestRemoveLocal` literal lists (card 2); `anchorchange_integration_test.go:237` (card 2); `livestate_verbs_test.go:301,646` permitted roots (card 2, kept); boardengine `TestReconcileOrigin_EndedRuns` (card 2); beamcli `TestTearDownLeftovers…` (card 2); ideengine `checkPrimeWritesHubWorkspace`, `checkBeamOpensBeamWorkspace`, `checkPrimeSeedWritesHubWorkspace`, `checkPrimeSplicesSettingsAndRegenerates` (card 2); ideengine `checkPrimeWriteFailure`, `checkSkipsTrackedVSCode` (prime step), `checkPrimeSettingsReadFailure` — **not covered**; machinecli `start_test.go:214` (path only, no card needed).
2. Card 2 — prime settings read moves from fabric's regeneration into the IDE builder. Tests resting on the regeneration failing on unreadable prime settings: `TestRegenerateHubWorkspace/FailsOnUnreadablePrimeSettingsAndWritesNoFile` (card 2 deletes it), ideengine `checkPrimeSettingsReadFailure` (not covered), `TestVerbsRegenerateHubWorkspace/FailedRegenerationWarnsAndLeavesTheVerbResultAlone` (`verbs_regenerate_integration_test.go:62-90`) — **not covered**.
3. Card 2 — `InstallWorkspaceContent`/`WorkspaceContent`/`workspaceMembers` deleted: users `cmd/lym/main.go`, `prerunseams_test.go`, `fabricengine/doc.go`, `hubworkspace.go`, `hubworkspace_integration_test.go`, `ideengine/spawn_hub_integration_test.go` — all card 2. docs/research mentions are measurement records (exempt).
4. Card 2 — `lymWrittenInPrime` with no builder lists no `.vscode` paths: the only fixture relying on it is `leaveLymsIgnoredFiles` (`clone_singlerepo_integration_test.go:91-92`), card 2. No `.vscode` fixture in fabriccli/cmd/lym/hubforge tests.
5. Card 3 (D12) — this concern's fabric tests' imports above fabric: `clone_singlerepo`, `shortnamebinding_clone`, `worktreeseam`, `add_runrecords` (card 3); `hubworkspace_integration_test.go` (card 2); `livestate_verbs_test.go` (its `cloneHubResetRealHubCase` drives `fabriccli.CloneAndWire`, `livestate_verbs_test.go:87,1013`) — **not covered**.
6. Card 8 — `addFailAfterWarpHook` fires in the `ActionHookInstall` runner whose failure the rule reads past: reader `TestVerbsRegenerateHubWorkspace/AddFailedByTheHookStillRegenerates` (`verbs_regenerate_integration_test.go:41-46`) wants Add to return the injected error — **not covered/broken**.
7. Card 8 — `rollbackAdd`/`addWarpBranch` deleted: mentions in `add.go`, `livestate_verbs_test.go`, `mutation_record_integration_test.go`, `remove_archive_integration_test.go` — card 8 covers all.
8. Card 9 — `switchOrForkWeft`/`rollbackSwitch` deleted: only `checkout.go` — card 9.
9. Card 4 — exclude/name-set helpers deleted: `excludePatternFor` (doc.go, export_test.go, junction.go, scratchlink.go, junction_test.go deleted test) covered; `stripExcludeLines`/`excludeLinesToStrip` (junction.go, unwire_exclude_test.go) covered — heddlecli/heddleengine matches are their own local helpers, unaffected; `dedupUnion`/`filterHubReserved` (junctionnames.go, junctionnames_test.go, structuraldirs_test.go) covered via `wiredNamesFromConfig` and deleted tests.
10. Card 5 — `scratchLeave`/`scratchFailure` deleted: only scratchlink.go — card 5.
11. Card 6 — `originTaskBranchByName`/`originOtherPrefixBranch` deleted: only pairbranch.go — card 6.
12. Card 10 — `hubWork`/`hubWork.all` deleted: only clone.go — card 10.
13. Card 1 — `workspaceLayout`/`beamWorkspace`/`workspacePair` deleted: only hubworkspace.go/hubworkspace_write.go — cards 1, 2.
14. PATTERN/pattern text naming the vscode import or content hook: none found.

**Findings**

1. BLOCKING · consistency · `_lym/plan/02-workspace-builder-seam.md` (Tests outside fabric) — Card 2 names four ideengine checks to install `&Workspace` but misses three that need a builder and run after the builder-installing steps restored nil: `checkPrimeWriteFailure` (wants error "write workspace file"; with no builder nothing is written, so Spawn succeeds and launches), `checkSkipsTrackedVSCode` on the prime (asserts the hub workspace file is written), and `checkPrimeSettingsReadFailure` (wants Spawn to fail on the settings read and no file; without a builder the regeneration reads no settings). Evidence: `internal/ideengine/spawn_hub_integration_test.go:651-705`, `internal/ideengine/spawn_clean_integration_test.go:191-196`, `spawn_scenario_integration_test.go:96-111`.
2. BLOCKING · consistency · `_lym/plan/02-workspace-builder-seam.md` (Tests in fabric) — `TestVerbsRegenerateHubWorkspace/FailedRegenerationWarnsAndLeavesTheVerbResultAlone` makes the regeneration fail by planting a directory at the prime's `settings.json`; under the echo builder fabric no longer reads settings, so the regeneration succeeds and the subtest's "no file_written" and "warns lym fabric reconcile" assertions fail. Card 2 neither rewrites nor deletes it. Evidence: `internal/fabricengine/verbs_regenerate_integration_test.go:62-90`; `hubworkspace.go:182-185`.
3. BLOCKING · consistency · `_lym/plan/08-add-flow.md` (Actions: `addFailAfterWarpHook` in hook-install runner) — the test hook's error returns as a failed `ActionHookInstall`, which `AddRule` reads past ("the store and hook failures read past"), so Add neither rolls back nor fails; `AddFailedByTheHookStillRegenerates` asserts Add's error is non-nil. The card does not list that test. Evidence: `internal/fabricengine/verbs_regenerate_integration_test.go:36-47`; `add.go:575-587`.
4. MEDIUM · scope · `_lym/plan/03-fabric-test-imports.md` (Intent's file-name-filtered search) — `livestate_verbs_test.go` is a test of this concern (its `CloneHubReset/RealHub` row drives the clone through `fabriccli.CloneAndWire`) and keeps importing `internal/fabriccli`, which D12 bars; card 3's filter leaves it out and no card moves or rewrites the row. Evidence: `internal/fabricengine/livestate_verbs_test.go:87,993-1020`.

Tool calls:
1. grep internal/cmd/docs/pattern for every symbol cards delete — to find readers outside the pre-read.
2. Read heddle stripExcludeLines matches, structuraldirs_test.go uses, junction_test.go excludePatternFor test, and verbs_regenerate lines 80-110 — to judge outside matches and the regeneration-failure subtest the pre-read cut off.
3. grep fabric tests for `.vscode`/`settings.json` and pattern/ for vscode/hook text — to find lymWrittenInPrime fixtures and doc text the pre-read lacked.
4. Read clone_singlerepo/gitexclude test `.vscode` lines and PATTERN-fabric-boundary import text — to confirm the fixture card 2 covers.
