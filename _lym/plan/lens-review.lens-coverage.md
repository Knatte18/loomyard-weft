```yaml
lens: coverage
outcome: reported
```

Coverage review of plan cards 1–11 against the decision record and the branches each card adds.

1. **BLOCKING — Card 2 (D5, the Warp-SHA trailer).** The weft commit's Warp-SHA would name the warp HEAD from before the warp commit.
   - Today `commitWeftLocked` reads the warp HEAD only after `commitBothSides` has run the warp commit (`internal/fabricengine/commit.go:240-250`, then `recordsgit.go:218`), so the trailer names the warp commit made in the same call.
   - Card 2 reads `FieldCommitWarpHead` under the lock and then lists the warp `ActionCommit` and `ActionWeftCommit` in one list, with the warp SHA already in `ActionWeftCommit`. The card names no reread and no list end after the warp commit.
   - No planned row asserts that a both-sides commit's Warp-SHA names the new warp commit. The "both sides listing warp before weft" row checks order only.

2. **MEDIUM — Card 2 (invalid tag after a warp commit).** The order of an invalid tag against a warp commit is unstated and has no row.
   - Today the warp commit lands first, and the invalid tag then fails the weft side as a `*PartialCommitError` with the warp SHA set (`recordsgit.go:226`, `commit.go:256`).
   - If `CommitWeftMessage` runs while the rule builds the list, an invalid tag fails before the warp commit runs.
   - The row "an invalid tag failing the weft side" does not say the warp commit is listed and lands first.
   - The tier1 test that held this case, `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted`, is deleted by card 1.

3. **MEDIUM — Acceptance criterion "A test per moved verb shows its printed mutations array unchanged" (D4, D5).** Only cards 2 (`TestCommit_ResultFields`) and 4 (the move row of `TestAnchorChange`) plan such an assertion.
   - Card 1 changes `CommitWithTrailers`, `CommitEmptyWithTrailers` and `CommitAnchoredPathsWithTrailers`, which record `commit_created`.
   - Card 6 changes `snapshotTag`, which records `tag_created` (`snapshotuncommitted.go:295`).
   - Card 4 changes the integrate path. None of these gets a mutations assertion.

4. **MEDIUM — Acceptance criterion "Each flow shape has one tier1 seam test that asserts the snapshot its phases read on a real hub" (D2, D6).** Card 2 adds a new flow (`CommitRule` with phases) and card 4 adds `AnchorApplyRule`. Neither plans a tier1 test that asserts the snapshot its phases read on a real hub; both rely on unchanged tests that assert end state only.

5. **MEDIUM — Card 3 (checkout and reconcile reads).** The engine reads of the empty marker and the move record by checkout and reconcile lose their only real-hub test.
   - Card 3 drops the `EmptyMarker` and `MoveRecord` rows of `TestCheckout_RefusesAnotherAnchor` (`checkout_anchor_integration_test.go:140-156`).
   - It also drops the `PairWeft` and `PairWeftWithMoveRecord` rows of `TestReconcile_RefusesEmptyAnchorMarkerInsteadOfWiringAtTheRoot` (`reconcile_empty_anchor_integration_test.go:58-69`).
   - The previous part kept those rows for exactly "the anchor, marker and move-record reads" (c600b32ab message).
   - Core rows hold only the wording, not that checkout's reader calls `emptyMarkerStop` or `moveRecordStop`, or that reconcile reads a pair weft's move record.

6. **MEDIUM — Card 4 (refusals left without a row).** Several `BeginAnchorChange` and `Apply` refusals become unreached.
   - Dropped from `TestAnchorChange` with no core row in their place: the refusal of a target other than a killed record's (`AnchorChange.resume`, `anchorchange.go:234-236`), and the "no committed marker, run reconcile" refusal (`AnchorChange.start`, `anchorchange.go:175-176`).
   - The `.lym` already standing at the target refusal (`anchorchange.go:197-198`) is named neither among the kept rows nor among the core rows.
   - The "no fetched upstream to integrate" refusal (`AnchorChange.integrate`, `anchorchange.go:469-470`) has no planned row.
   - `TestAnchorChangeFlow`'s rows cover kinds, landed, the both-`.lym` refusal, action orders and rollback only.

7. **MEDIUM — Card 7 (code-tip machine read).** The branch where `OriginCodeTip` reads the machine from a status record at the transition commit becomes unreached in fabric.
   - `plantRunTransition` will write no status record, so every code-tip test takes the no-status path.
   - The card says shed's adapter tests in `internal/fabriccli` hold the machine. Those test the codec, not fabric reading the status at the transition commit (`originreads.go:243`).
   - No test asserts the machine today either (`codetip_integration_test.go:94` blanks it), but D13's rule is that the read is still exercised with the installed adapter as fixture.

8. **MEDIUM — Card 8 (live-state matrix at one anchor).** Root-anchor cells are cut on an argument, not a test.
   - The claim "backend reaches every path the root anchor reaches" is argued with no test.
   - The root anchor's own join paths (`"."` exclude lines such as `/_lym`, root-level containment) go unexercised by the destroy-guard and oracle cells.
   - The same holds for `TestCloneHubReset`.

9. **MEDIUM — Fidelity to the answer key (Delivers: "the cross-verb livestate, onerepository_lifecycle and droplocal tests and export_test.go reduced to what no other test guards").** Two of these are not reduced.
   - No card reduces `droplocal_integration_test.go` (`TestDropLocal`).
   - `export_test.go` loses only `CorrIndexForTest` (card 8) and two helpers (card 1). Several helpers used only by tests the cards cut are not pruned, such as `TreeAnchorForTest` and `MoveLockPathForTest` (scratchpad `usage.txt`).

10. **MEDIUM — Card 9 (D12/D13 guards).** No row reaches either guard's failure branch.
    - `TestClosure` covers only the closure walk.
    - Nothing tests the "above fabric" classification: a cut module, a package whose closure holds `fabricengine`, the `hubforge` exception, an admitted kit against a barred kit such as `boardkit`.
    - Nothing tests that either guard fails on a barred import.
    - The card says each guard "is reached" by card 7's removed imports or by a hypothetical `shedengine` import, but neither is a planned test input, and on the tree as planned both guards only ever pass.
    - The `RequireFloor` vacuity branch also has no row.

11. **LOW — Card 5 (`WeftProbeVerdict` rows).** The verdict rows miss two branches: a binding file whose value is blank, which falls through to the anchor checks (`recordsprobe.go:127-135`), and an anchor at HEAD, as against only on the main weft branch (`recordsprobe.go:106-115`).

12. **LOW — Card 1 (deleted tier1 invalid-tag test).** The reason given for deleting `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` is that `AppendSnapshotTrailers` validates tags "on every path". Card 2's `CommitWeftMessage` drops tags unvalidated on an unborn warp, so the claim is false as worded. Behaviour matches today, but the stated reason does not hold.

Tool calls:
- Grepped `codetip_integration_test.go` for machine assertions, and `checkout_anchor_integration_test.go` and `reconcile_empty_anchor_integration_test.go` for their marker and move-record rows. My context held only the subagent summary, not these files' row names and lines.
