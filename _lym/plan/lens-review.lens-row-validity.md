```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I checked each planned test row: does its input reach the branch it claims, would it fail if the code were wrong, and does the test-economy rule admit it.

**Findings**

1. **MEDIUM — Card 1, `TestWindowVerbs_TmuxCalls` window-target subtest (D2's pin of add's window-target choice).** The assertion as written cannot isolate the window-target reads.
   - The card asserts that "the first window-target resolution reads `sessionListVerb` and then `markerListVerb`".
   - `callVerb` maps every `list-panes -s` to `sessionListVerb`, whatever its format. On the `AddStrand` path more than one call produces it:
     - the target read itself, `internal/reedengine/windowtarget.go:45`, with `sessionPaneWindowFormat`;
     - `ensureShellWindowLocked`'s `listSessionPaneWindows`, `windoworder.go:86`, with the same `sessionPaneWindowFormat`, reached from `spawn.go:322` and `paneoptions.go:102` right after `paneoptions.go:96`'s `strandWindowTargetFor`;
     - the reconcile's window-pane listing, the `windowPaneFormat` session listing that `answerWindowPanes` scripts.
   - So `fake.Sequence(sessionListVerb, markerListVerb)` interleaves several readers. A test that takes its first two entries pins whichever call comes first, not the target choice.
   - The state also has to carry no `PaneGeneration` stamp, or the live one. Otherwise `adoptPaneGenerationLocked` clears the Selvage binding (`generation.go:153-154`), `recordedPaneIDs` returns nil (`selvagepane.go:235-239`), and the `list-panes -s` read never happens. The card does not say this.
   - Fix: pin the whole ordered call list of the add, or assert the adjacent pair of a `list-panes -s … sessionPaneWindowFormat` call followed by a `list-windows … strandsMarkerFormat` call, read from `Calls()`. Also state that the saved state carries `SelvagePaneID: "%9"` and no generation stamp.

2. **LOW — Card 1, shell-window subtest.** The new "ordered assertion per case of the `list-panes -s`, `list-windows`, `rename-window`, `set-option` and `move-window` calls `ensureShellWindowLocked` makes, read with `fake.Sequence`" cannot select only that function's calls.
   - Every case runs through `OpenWindow` and `AttachArgv` (`windoworder_test.go:170` cases).
   - `AttachArgv` also runs `pinGeometryOptionsLocked`'s 18-plus `set-option` calls (`windowsize.go:84-119`) and the attach window reads.
   - `OpenWindow` runs the own-window `list-windows` placement.
   - So a bare `Sequence` over those verbs either holds about 20 literal sequences full of unrelated calls, or tests nothing specific.
   - Fix: filter by argv (`rename-window`, `move-window`, `set-option` carrying `automatic-rename` or `shellCheckFailedOption`, `list-windows` carrying `sessionWindowFormat`), or say the literal is the whole filtered sequence of the verb.

3. **MEDIUM — Test economy, cards 2, 5 and 11 against card 1.** Rows inside the merged family tests repeat the new tables, and nothing in the plan ever removes them.
   - Card 2's `planShellEpisode` rows (Warn/Info/Debug and set/unset) repeat what `TestEnsureShellWindow`'s cases assert. Card 1 keeps every case, via Warn/Info `countLogLines` and the episode `set-option` argvs.
   - Card 5's `TestPinArgvs` repeats the geometry subtest card 1 keeps:
     - its `shellOptionArgvs` rows repeat `ShellPinsFollowTheOptionPins` (empty shell path gives no pin) and `ASessionStartsItsShellThroughDefaultCommand`;
     - its `statusFormatPinArgvs` rows repeat `AllOptionsIssued`'s ordered 18 `set-option` argvs, whose first six are the `-g` status pins (`windowsize_test.go:51`).
   - D5 deletes "the tier0 `fakeTmux` tests that re-check a pure rule a table already holds". But card 11 deletes only tests the redundancy report lists as removable, and the report judges whole top-level tests (`cmd/testtiming/redundancy.go`, the `verdict` struct). It can never flag a repeated subtest inside `TestWindowVerbs_TmuxCalls`.
   - Fix: give card 11, which runs after cards 2 and 5, an explicit trim. Keep one case per call shape in the shell-window and geometry subtests, and drop the cases the tables decide. The extraction cards still pass unchanged.

4. **LOW — Card 5, `TestPinArgvs`.** "One `-g` `status-format[i]` pin per line of `statusFormats` in order" takes its expected value from the slice the function under test loops over (`windowsize.go:52,59`), so the row passes by construction.
   - The testing rule says expected values come from literals.
   - Fix: write the four expected argvs as literals naming `statusFormatButtons`, `statusFormatSessions`, `statusFormatToggles` and `statusFormatActions` at indices 0 to 3, not an iteration over `statusFormats`.

5. **LOW — Card 12, `placementModeFrom` rows "an inheriting and a pinned mode".**
   - These rows assert `kwinplace.Mode(perTask, machineMode)`, which is a rule of `kwinplace`. D7 deletes a test that re-checks a rule a lower package tests.
   - Fix: the rows assert only `modeFrom` across its three sources, plus one mode row that proves the pass-through.

6. **LOW — Card 12, `titlePrimeName` and `windowTitleFallback`.** They are one-branch pass-throughs whose rows add little a flow row does not already catch. The decision record asks for the title fallbacks as table rows, so I am only noting it. Folding both into one `terminalWindowTitle` decision function, taking the resolve error, prime name and prime error, would give the table a real decision to cover.

7. **LOW — Card 10, `TestShowToggleOutcome`.** It moves from tier1 into the tier2 `TestServer_RealTmux` with its `recordingTmux` stand-in (`slacktoggle_test.go:21,54`), but it starts no tmux. `PATTERN-test-speed` puts a test at the lowest tier that fits it. The card's reason, the acceptance criterion's list of tier1 and tier2 functions, could equally be met by moving it into the tier0 `TestServerVerbs_TmuxCalls`, if it spawns nothing. Card 10 should state why it needs tier1 or higher, or place it at the lowest tier.

8. **LOW — Card 13, `TestTentedRefusals`.** It asserts membership in `tentedRefusedVerbs` and the constructor's `errors.Is`. It never reaches the refusal branch at `internal/reedcli/cli.go:207`, nor the `remove.go:160` wiring.
   - The rubric says "a test that calls only a refusal's error constructor does not reach the refusal".
   - D3 asks only for refused-or-allowed per verb and flag set, so this is not a gap against D3. The card should not claim the table proves the tented pre-run refuses.

**Further tool calls**
1. `recordedPaneIDs`, `spawn.go`'s `loadOrInitStateLocked`/reconcile, `generation_test.go` 125-186: to check that card 1's window-target and server rows reach their branches; my context lacked these bodies.
2. Callers of `strandWindowTargetFor`, `ensureShellWindowLocked` and `ensureSelvagePaneLocked`, plus the head of `AddStrandUnless`: to check what interleaves with card 1's window-target reads; not in my context.
3. `validateSwitchFlags`, `validateFollowFlags`, `Command()`, `NoBrokerRequest` and `TestValidateButtonFlags`: to check card 13's rows; their bodies were not in my context.
4. `TestSmokeCrashRecovery`'s body: to check card 16's swap to `smokeReapLaunchCmd` keeps its assertions valid; only the inventory summary was in my context.
5. Grep of `watchdogreap_integration_test.go` and `TestStatus_ReportsRetiringPerStrand`: to check card 18's prefix-sibling claim and card 19's retiring deletion; the assertions were not in my context.
