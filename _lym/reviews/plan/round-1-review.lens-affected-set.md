```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I listed what reads or asserts it outside the card and which cards cover that.

**Per change: the set found and the cards that cover it**

- **Card 1 deletes `bindingsplan_oplock_test.go` and `windowtarget_test.go`, and moves `TestPasteSubmit`, `TestEnsureShellWindow`, `TestPinGeometryOptionsLocked` and `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession`.**
  - No kept file uses a helper defined in either deleted file. `answerGenerations`, `bindKeyArgvCount` and `wantButtonRowArgv` stay in their files.
  - One citation is left stale: `internal/reedengine/bindings_test.go:4` names `bindingsplan_oplock_test.go`. No card covers it.
- **Card 6 moves the helpers that kept and tier0 files use.**
  - The cross-file users I found: `mustTmuxOutput` (contract file), `stateStrand` (`strandplan_test.go`), `newColdScratchEngine` (contract file) and `panePID` (`sessionreads_test.go`). Card 6 covers all of them.
  - The header of `realtmux_helper_test.go` describes only real-server fixtures and the recorder. The helpers moved in fit that description, so the header stays true.
- **Cards 7 to 10 delete the reedengine tier2 files.** The only cross-file helper users are the ones card 6 moves. Comments in kept tier0 files that cite the deleted files:
  - `lifecycleplan_test.go:3` cites `lifecycle_integration_test.go` (card 10);
  - `namerepair_test.go:3` cites `namerepair_integration_test.go` (card 7);
  - `overlay_test.go:5` cites `overlay_integration_test.go` (card 8);
  - `ownwindow_test.go:184` cites `ownwindow_integration_test.go` (card 8);
  - `spawn_test.go:3` cites `spawn_integration_test.go` (card 7);
  - `strand_test.go:10` cites `strand_integration_test.go` (card 7);
  - `tmuxconf_test.go:84` cites `tmuxconf_integration_test.go` (card 10);
  - `window_test.go:3` cites `window_integration_test.go` (card 8);
  - `windoworder_test.go:4` and `windoworderplan_test.go:4` cite `windoworder_integration_test.go` (card 8).

  No card covers these; the grep in card 11 reads only non-test files.
- **The production comments `doc.go:49,56,244,258,282` and `generation.go:42`** cite only the enforcement files and the kept contract tests. Covered: cards 11 and 19 keep them.
- **Cards 14 to 18 delete reedcli files and move helpers.**
  - Cross-file users: `stopWatchedSession` (`watchdog_integration_test.go`), `envelopeError` and `selvagePaneID` (`cli_integration_test.go`), `runUnlessNameSteps` (`cli_integration_test.go`) and the `linux*` proctree helpers (`smoke_test.go`). Cards 14 and 17 cover them.
  - One citation is left stale: `internal/reedcli/smoke_test.go:78` names `smoke_proctree_test.go`, which card 17 deletes. Card 14 rewrites only the rig's header comment, so it misses this line.
- **Card 17 deletes the `TestSmokeTeardown`, `TestSmokeAttach` and `TestSmokeSessionReconcile` subtests.** `tools/sandbox/SANDBOX-REED-SUITE.md:254,275,325,363,364,388` cites them, and card 17 covers every one of those lines. No other file outside `docs/` and `_lym` cites the deleted reed tests.
- **Guards that list reed paths.** `cmd/lym/cwdmutation_test.go:32,50` names `cli_integration_test.go`, which is kept. `cmd/lym/tiersleep_test.go:20` names `barpush_test.go`, which is kept. `cmd/lym/filelength_test.go:47` names production code only. The overview covers all three.
- **Cards 12 and 13 change reedcli functions.** Signatures, callers and messages are unchanged. `cmd/lym/stencilseedgate_test.go:25` walks `reedcli.Command().Commands()`, and no card changes the subcommand set.

**Findings**

1. **MEDIUM, class design. Location: card 11 (`_lym/plan/11-reedengine-redundancy-cut.md`), step "a grep of the package's non-test files", and card 19 (`_lym/plan/19-reedcli-redundancy-cut.md`), its matching grep step.**
   - Summary: the plan finds stale citations of deleted test files only in non-test files, so the comments in kept test files that cite files cards 1, 7–10 and 17 delete go stale with no card fixing them.
   - Missed members:
     - `internal/reedengine/bindings_test.go:4`
     - `internal/reedengine/lifecycleplan_test.go:3`
     - `internal/reedengine/namerepair_test.go:3`
     - `internal/reedengine/overlay_test.go:5`
     - `internal/reedengine/ownwindow_test.go:184`
     - `internal/reedengine/spawn_test.go:3`
     - `internal/reedengine/strand_test.go:10`
     - `internal/reedengine/tmuxconf_test.go:84`
     - `internal/reedengine/window_test.go:3`
     - `internal/reedengine/windoworder_test.go:4`
     - `internal/reedengine/windoworderplan_test.go:4`
     - `internal/reedcli/smoke_test.go:78`
   - Evidence: the git grep output for `_integration_test.go`, `smoke_*_test.go`, `windowtarget_test.go`, `bindingsplan_oplock_test.go` and `slacktoggle_test.go` in kept reed test files. The decision record's Scope keeps true "the guards and docs that name a reed test file or test by name" (`_lym/discussion/decision-record.md:70`).
   - Fix: widen the citation grep in cards 11 and 19 to every kept `_test.go` file of the package, and have card 14 rewrite the `smoke_test.go:78` comment along with the header.

I created no throwaway repository.

Tool calls:
1. Each deleted file's top-level helpers, checked against the kept test files that use them. The manifest did not have helper use across files for every deleted file.
2. `Test*` names cited in reed production files, and the citations of the deleted and moved tests across the repository. The manifest grep covered file names, not test names.
3. Test-file and tier mentions in the two `doc.go` files, and reed paths in guards, testkit, pattern and config files. Needed to check for guards keyed by directory that the earlier grep missed.
4. How `cmd/lym/stencilseedgate_test.go` uses reedcli, and who cites `switchseed`. Needed to check whether card 19's deletion of `smoke_switchseed_test.go` reaches a guard.
5. The headers of `contract_integration_test.go`, `realtmux_helper_test.go`, `serverpanes_integration_test.go` and `ensuresession_integration_test.go`. Needed to check whether card 6's moves make the description of a kept file false.
