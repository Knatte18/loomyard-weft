```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I traced what reads or asserts it outside the card, and which cards cover that set.

**Per-change sets and the cards that cover them**

1. **Card 2: the ending helpers (`halt`, `stuck`, `fail`, `landingHalt`, `lockEnding`, `gateEnding`) take a `Stop`.** Their callers are 171 non-test call sites in 15 production files of `internal/landingshed`; no test calls them.
   - `finalize.go`: card 2 partly; cards 4 and 5 partly.
   - `finalize_land.go`: card 2 (`landCheck`).
   - `finalize_owner.go`: card 5.
   - `finalize_queue.go`, `finalize_join.go`, `finalize_gather.go`, `finalize_batch.go`: card 3, partly.
   - `finalize_preverify.go`: card 5.
   - `finalize_pr.go`: card 6, partly. `githubFailure`, `pushTask` and `tentedHalt` are in no card.
   - `prreview.go`: card 6, partly (15 `halt` calls).
   - `fixerrun.go`: card 4, partly. `fixerOutcome.haltRow` is in no card.
   - No card at all: `autorun.go` (2 `halt`, 1 `fail`), `beamdescribe.go` (16 `fail` calls in `DraftBeamDescription`, `RecordBeamDescription` and `ReplaceBeamDescription`), `straylymdirs.go` (2 `halt`, 1 `fail`), `landingrecord.go` (`keptRecordFailure`).
   - Cards 3 to 7 run after card 2, so card 2's own build needs every call site.
2. **Card 8 moves `plainTrackedHub` and `commitTrackedFilesAndAddPairs` into the rig.** Their users are `finalize_integration_test.go` (17 uses) only. Card 8 covers them.
3. **Card 14 moves `beamHub` and `beamPairSlug` and deletes `hubtemplates_integration_test.go`.** Their users are `anchor_integration_test.go` (3), `hubpull_integration_test.go` (2) and the template file itself. Card 14 covers the users. Its file deletion has no `**Delete:**` target.
4. **Card 16 moves `plainPairShape`, `primedPair`, `registerLiveProcess` and `holdRunLockFromLiveProcess` into the rig.** Their users are `handover_integration_test.go`, `leftover_integration_test.go`, `removalseams_integration_test.go`, `runread_integration_test.go` and the tier2 `teardown_integration_test.go`. All are `package pairteardown_test` with `//go:build !windows`, which the rig carries. Card 16 covers them.
5. **Card 21 deletes `TestReadRun`, `TestPushRun_*`, `TestHandOverOwnedElsewhere`, `TestRemoveOrphanPair`, `TestTeardown_OriginSeams` and others.** Text that names them:
   - `pattern/PATTERN-run-fsm.md:21` ("Held by … `TestReadRun` in `internal/pairteardown`") and `:70` (`TestPushRun_HandsOverOnATakeover`): no card.
   - `internal/pairteardown/followup.go:21` (a comment, "TestReadRun pins runShedRow against the recipe package's value"): inside card 21's unit target, but its Intent names only `teardown.go`'s comment.
   - `docs/research/test-git-call-sources.md` and the speed reports: measurement reports, exempt.
6. **Card 22 deletes the `TestCommand_*` flows, `TestRemover` and `TestAcquireBranchLock_…`, and card 13 deletes `fabriccli`'s `TestRemoveVerdict`.** Only their own doc comments name them; nothing in `cmd/`, `docs/` or `pattern/` does. Covered.
7. **Card 20 deletes the always-alive `parentlock.Store` of `newTestDeps`.** `newTestDeps` is also `NewTestDeps` through `export_test.go`. Its callers: `finalize_test.go` (17), `finalize_owner_test.go` (4), `finalize_gate_test.go` (3), and `autorun_test.go`, `finalize_queue_rules_test.go`, `guardedrows_test.go`, `premerge_test.go` (2 each). `commitstatus_test.go`, `finalize_handoff_test.go`, `finalize_landingrecord_test.go`, `finalize_land_test.go`, `finalize_merge_test.go`, `finalize_pr_test.go`, `finalize_verify_test.go`, `publish_test.go`, `verifygate_integration_test.go` and `parentmerge_test.go:165` (through `NewTestDeps`) each call it once. Card 20 covers the package, but step 2 keeps several of these files and step 3 deletes the store with no account of them.
8. **Cards 20, 21 and 22 change rows of `loom-landing.md` and `fabric-batten.md`.** Neither sub-report has a preamble of its own. The index entry and preamble of `no-fake-other-modules.md` are card 22's. Covered.
9. **Card 2 adds a `landingcore` row to `docs/overview.md` and a section to `PATTERN-leaf-packages.md`, and adds `landingcore` to `landingshedAllowedImports`.** Covered by card 2.

**Findings**

- **BLOCKING · design · card 2 (`_lym/plan/02-landingcore-finalize-steps.md`, the `Stop` bullet and the ImpactSummary).** Changing the six ending helpers to take a `Stop` changes their parameters at 171 call sites in 15 files. Card 2 lists only the helpers, as plain Edit targets with no re-sign arrow, and its ImpactSummary says signatures are unchanged.
  - Members no card lists: `autorun.go`; `DraftBeamDescription`, `RecordBeamDescription` and `ReplaceBeamDescription` in `beamdescribe.go`; `straylymdirs.go`; `keptRecordFailure` in `landingrecord.go`; `fixerOutcome.haltRow` in `fixerrun.go`; `githubFailure`, `pushTask` and `tentedHalt` in `finalize_pr.go`.
  - Card 2 also lacks the callers that cards 3 to 7 list. They come after card 2, so card 2 cannot compile at its own gate.
  - Evidence: the per-file caller counts for each helper in `internal/landingshed/*.go`, and the helper signatures in `stuck.go`.
- **MEDIUM · consistency · card 21 (`_lym/plan/21-pairteardown-cut.md`, steps 1, 2 and 6).** `pattern/PATTERN-run-fsm.md:21` and `:70` name `TestReadRun` and `TestPushRun_HandsOverOnATakeover` as the tests that hold that pattern, and card 21 deletes both. The `followup.go:21` comment also names `TestReadRun`. No card lists the pattern background, and card 21's Intent names only the `teardown.go` comment.
- **MEDIUM · consistency · card 20 (`_lym/plan/20-landingshed-cut.md`, steps 2 and 3).** Step 3 deletes the always-alive store of `newTestDeps`. Step 2 keeps files that build on `newTestDeps`: `finalize_gate_test.go` (3), `finalize_test.go` (17), `finalize_handoff_test.go`, `finalize_pr_test.go` and `verifygate_integration_test.go`, along with other callers such as `parentmerge_test.go:165`. The card does not say what lock store those kept tests get, or that each of their checks still holds. Evidence: the `newTestDeps` call counts and `export_test.go:6`.
- **LOW · consistency · card 14 (`_lym/plan/14-fabriccli-rig-flows.md`, the Intent).** It deletes `hubtemplates_integration_test.go` but lists no `**Delete:**` target. Evidence: `internal/fabriccli/hubtemplates_integration_test.go:1`, `:15` and `:18`.

**Tool calls**

1. Grep for users of the helpers cards 8, 14, 16 and 20 move or delete, with the package and build line of each pairteardown user. The manifest listed only their definitions.
2. Awk for the enclosing functions of the ending-helper calls per file. The manifest had per-file counts only.
3. Grep of `docs/`, `pattern/` and `internal/` for the names of deleted tests. The manifest held no readers of test names.
4. The heads of the inventory sub-reports, the README index lines, and `cmd/` and gate config references. This checked the preamble rule and test-name pins outside the manifest.
5. `newTestDeps` call counts, the `export_test.go` and `parentmerge_test.go` hits, and the store lines in `publish_test.go`. These were the kept-test readers of card 20's deletion.

I created no throwaway repository.
