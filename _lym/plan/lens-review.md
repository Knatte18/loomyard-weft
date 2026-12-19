# Lens review

After the review, a gate finding renamed card 2's outcome type and its members.
`internal/gatecore/scope.go` already declares `TierShare`, so the type is now `FilteredShare` and the test is `TestDecideFilteredShare`.
The lens reports keep the earlier names verbatim.

Every lens fork returned a report; guard-reach reported no defect.
Duplicates across lenses are merged onto one line, naming each lens.
Card numbers are those of the plan after the review: the measuring cards 1 and 15 were removed and a card 8 inserted, so the old cards 2–14 are now 1–7 and 9–14.

- way-forward, MEDIUM — the D7 tier1 call's retry had no bound: fixed differently. The proposal was to cap the re-runs or state the figures as unmeasured. I capped it at one re-run, after which the card asks the parent with `lym creel post --parent --expect-reply`, naming the failing tests, since a failure at the base is no change the run can fix (card 1, and card 14 for the after call).
- way-forward, MEDIUM — the measuring cards committed only a git-ignored `.scratch/` file: fixed as proposed (fold). Both measuring cards were removed with `lym loom remove-card`. The before figures are now card 1's first step, before its own edits, and the after figures card 14's last step. The figures file is a `.scratch/` target of those cards, and neither card carries a `Commit:` line.
- way-forward LOW + coverage MEDIUM — the before figures went stale if the merge base moved after a parent merge: fixed as proposed. Card 14 reads the before lines and counts again at the landing's merge base as it stands then, and states the new ones when they differ. Card 1's tier1 cost figures stay.
- way-forward, LOW — a failed redundancy run had no next step: fixed as proposed. Cards 11 and 14 run it once more. When that fails too, they judge from the plan-time run, and the change description says so.
- row-validity, MEDIUM — card 5's VSTest counter rows took the boundary step before every write: fixed as proposed. A row's `boundary` field runs between the opening lines and the outcome lines, which keeps the source test's order and wants.
- row-validity MEDIUM + forced-edits MEDIUM — deleting `TestRunTierEndsAVSTestSummaryWithItsInvocation` left `runTier`'s invocation boundary untested: fixed as proposed (keep). Card 5 keeps the test, and its count falls by two instead of three. Card 11 lists it as kept.
- row-validity, MEDIUM — deleting `TestRunTierNamesEnvThatDiffersFromTheSession` lost the only check of `runTier`'s env-line wiring and of the session-value leak: fixed as proposed (keep). Card 11 keeps it with that reason, and its count falls by seven.
- row-validity MEDIUM + coverage LOW — cutting `TestGateLoadRefusal_…` to Go-filled values let a wrong branch pass: fixed as proposed. Card 11 keeps one way-forward phrase per branch beside the Go-filled values, since the way forward is the branch's decision.
- row-validity, LOW — card 13's count figure said eleven where its targets give nine: fixed as proposed. The figure is now nine, and the overview matches.
- row-validity, LOW — `TestDecideSharedType` could be rows of `TestDecideTierShare`: fixed as proposed. Card 2 has one table over both rules, a row naming its function, and one baseline raise. `internal/gatecore` rises by one.
- forced-edits MEDIUM + coverage LOW — card 2 left hub seeders, config writers and runners outside the rig: fixed differently. Every listed declared helper moves:
  - the language fixtures, fixture writers and command runners go to `rig_test.go`;
  - the Linux-only `dotnetFarmRig`/`newDotnetFarmRig`, `runTierShell` and `runBuildShell` go to `farmrun_integration_linux_test.go`;
  - reportengine's `world.wakeRun`, `motifRun` and `world.exactRun` go to `fake_test.go` (card 12).

  I did not make the proposed move of the inline `hubforge.CopyHub` and `gitkit` calls. A call declares no builder, which is D3's criterion, and these calls are already the shared builders, so card 1 says they stay.
- forced-edits, LOW — the `.scratch/` redundancy files existed already and the cards cited the plan-time run: fixed as proposed. Cards 11 and 14 say their own run rewrites the file and that they judge from what it writes.
- coverage, MEDIUM — card 2 dropped the dotnet filtered segment, so the printed line and the `dotnetimpact` fact went untested: fixed as proposed (keep the segment). Card 2 no longer edits `TestGateTest_ScopeFlows` and lists it under Uses. Card 3 no longer waits on card 2.
- coverage, MEDIUM — D4's narrow tier1 tests had no disposition: fixed with the new card 8, inserted with `lym loom insert-card`:
  - nine tests become steps of `TestGateTest_LiveFlowsOverOneHub` or `TestGateTest_DetachedRun_FrontLifeCycle`. Each is parallel and has no marker, checked by a grep of each body for `t.Parallel`, `Setenv` and `Skip`.
  - the four carddependents tests become one table, `TestCardPackageReach`.
  - `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` and `TestGate_ARefusedTenterStartRunsNothing` stay. Each calls `t.Setenv` and no `t.Parallel` (`test_integration_test.go`), while every kept flow is parallel. The overview's Shared Decisions record this departure from D4.
- coverage, MEDIUM — card 9 made two listener tables where D4 names one: fixed as proposed. `TestListener` is one table, a row naming its call, and card 9's count falls by eleven.
- coverage, MEDIUM — the `TestComputeTiming` pair at `timing_test.go:1088` and `:1100` was named a likely duplicate: disputed, premise false. Row 1088 leaves out a branch whose commit is `"unread"` on its name, before any read. Row 1100 builds pair branches with seeds and statuses, which the report reads before leaving them out (`internal/reportengine/timing_test.go:1088-1112`). The branches differ, and D4 drops only same-branch, same-outcome rows. Card 14 now cites that pair as read, in place of its unread claim that no other duplicate exists.
- coverage, LOW — D6 names one `-out` file and card 14 wrote another: fixed as proposed. Card 14's run writes `.scratch/test-redundancy-test-cut-gate-report.md`, splicing its package section beside gatecli's.
- coverage, LOW — the tier0 folds were partial:
  - the CLI refusals: fixed as proposed. Card 4 folds all four tests of `cli_test.go` into `TestCallRefusals`. The capped rows and the top-level test run without `t.Parallel`. The count falls by three.
  - the target tests: disputed, premise false. D4 says only that they go "into `internal/gatecli/testtargets_test.go`", not into one table, and card 4 does that.
  - VSTest outside the reader table: disputed, premise false. The VSTest reader is `readTRXResults`, which `TestReadResultFiles` holds. The counter rows belong to `TestCounters`, the counter's table.
  - `TestEmptyTierFailure` and `TestHostBusyShare`: fixed as proposed. Card 11 states their outcome: each is already its concern's table, of thirteen and six rows, and stays.
- coverage, LOW — counting `^func Test` also counts fixture source inside strings: fixed as proposed. Cards 1 and 14 leave out the seven fixture names, each named with its file.
