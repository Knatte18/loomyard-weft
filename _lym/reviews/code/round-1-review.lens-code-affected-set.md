```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for what calls, reads, asserts or documents it, and checked whether the diff leaves any of it wrong.

**Per change: the set found, and whether it is covered**

1. **`decideHandOff` and `landingHandOff`, new in `internal/landingshed/finalize_handoff.go`.**
   - Callers: `pushParent` (`finalize.go:1113`) and `landPrefix` (`finalize_batch.go:945`), both in the diff.
   - Seam docs: `deps.go:183-193` (`LandLocally`: "unless PushSkipped is set"; "Nil records no landing … commits the run's status records itself") and `deps.go:305` (`MarkTaskDone`: "only under PushSkipped"). Both still describe the behaviour, so they are covered.
   - Tests: the new tier0 table in `finalize_queue_test.go`, and the old real-git phase `WithPushesSkippedABatchWritesNoLedgerLanding`, which the diff removes. Covered.
2. **`mayBuildChain`, new in `finalize_batch.go`.**
   - Caller: the `leadBatch` loop (`finalize_batch.go:432`).
   - The `leadBatch` doc says "at most landing.batch_max times", and `Config.BatchSize` (`config.go:94-104`) is unchanged. Covered.
   - The old phase `AParentMovedAtEveryBatchGate…` is removed and the new tier0 rows replace it. Covered.
3. **`pushParent` doc comment rewritten in `finalize.go:1101`.**
   - `finalize.go` has 1711 lines and the `cmd/lym/filelength_test.go:43` ratchet entry is 1711, unchanged. Covered.
   - Whether the rewrite dropped a fact is a wording question inside the touched lines, so it is not this lens's.
4. **Fourteen loomcli tests and their helpers removed or renamed.** The removed tests include `TestFinalizeQueue_SingleRunFlow`, `TestFinalizeQueue_LandsABatch`, `TestFinalizeQueue_AFlakyBatchGate…` and `TestFinalize_IndexRowOfHandLandings`. The removed helpers include `addWorked`, `addFailing`, `fixingSeats`, `finalizingSeats`, `resolvingShuttle`, `recordFixerChange`, `callJoiningWhileYoung`, `stallOnce`, `amendMember` and `unsetUpstream`.
   - A search of `internal/`, `cmd/`, `pattern/`, `PATTERN.md`, `docs/benchmarks/` and `gate.yaml` finds no reference outside the four rewritten files.
   - The only other references are in dated measurement reports under `docs/research/speed/` (`loomcli-tier1-remeasure-2026-12-07`, `test-speed-remeasure-2026-12-07`, `test-time-remeasure-2026-12-06`). Those record past runs and are exempt. Covered.
5. **Helpers moved within the queue files** (`join`, `leader`, `headGate`, `recordedLines`, `detachedRuns`, `requireOutcome`, `landingsByRun`, `pushUpstream`, `beforeSync`, `onRestore`, `squashOntoParent`, `requireLandingStop`, `rev`, `parentHolds`).
   - Every remaining user is in the rewritten files.
   - `githubOrigin` is also used by `landlocally_integration_test.go`, and so is `requireTrailerMerge`; neither signature changed. Covered.
6. **`clearQueue(keep...)` became `clearQueue()`, and `enqueue` now always calls `SetOutcome`.** All callers are in the rewritten files, and the only `enqueue` caller passes an outcome. Covered.
7. **`landedCommits` lost its `empty` and `sizes` fields.** `recordLandings` is used only in the integration and batch files, and neither reads those fields any more. Covered.
8. **`newQueueHub` takes a template and seeds stencils with `seedStencilCopies`; the `stencilkit.Seed` call is gone from the queue hub.** `seedStencilCopies` (`hubfixture_helper_test.go:121-150`) is unchanged and its doc still holds. Covered.
9. **`newRegisteredRunsFixture` split out of `newRunsFixture`** (`runshub_helper_test.go`).
   - Callers of `newRunsFixture` (`landlocally_integration_test.go`, `parentpush_integration_test.go`) are unaffected.
   - The `runsHubStartStates` doc (`runshub_helper_test.go:23`) is left wrong; this is finding F1.
10. **The four new hubforge registrations** (`loneTemplate`, `batchTemplate`, `bisectTemplate`, `indexRowTemplate`) are package-level `*hubforge.Registration` values passed to `CopyRegistered` (`hubforge/template.go:441`), which builds one template per registration. That is one registration per flow start state, so it is covered.
11. **The change description's table of tier0 tests that now hold the cut rules.** Every test and row it names exists:
    - `finalize_batch_test.go`: `TestMemberMayLand_…`, `TestMemberStands_…`, `TestTakeBatchEntries_…`, `TestJudgeBatchGate_…`, `TestChainBisection_…`.
    - `finalize_queue_test.go`: `TestChainFacts_…`, `TestStepAfterBisection_…`, `TestLeadDecision_…`.
    - `finalize_join_test.go`: `TestJoiningRun_…`, `TestLeaderTakesRun_…`.
    - `landingqueue/queue_test.go`: the `JoinKeepsLandedOnlyForTheSameHead` and `PruneRemovesOnlyADeadOwnerWithoutOutcome` rows.

    Covered.
12. **The study's preamble outcome and its `docs/research/README.md` entry.** Both are updated, the status line is untouched, and PATTERN-research-preamble is satisfied. Covered.
13. **Commit messages and departures.** None of the four commits in c096833ec..HEAD carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, so there is nothing to judge here.
14. **Declared PATTERN changes.** The directive declares none, so nothing is checked.
15. **Stencil wording.** The diff changes no stencil.

**Findings**

- **F1**
  - severity: LOW
  - class: consistency
  - location: `internal/loomcli/runshub_helper_test.go:23`
  - summary: The `runsHubStartStates` doc still says it "lists every start state a landing test copies; add a new one here". The diff adds four landing-test start states (`newQueueTemplate` in `finalize_queue_integration_test.go`, called from each flow file) that reach `CopyRegistered` through the new `newRegisteredRunsFixture` and never through that list, so the doc is now false.
  - evidence: `runshub_helper_test.go:23-29` and `:31-65`, `finalize_queue_integration_test.go` `newQueueTemplate`/`newQueueHub` (diff part 2, lines 370-414).
  - fix: narrow the doc to the start states `newRunsFixture` copies, for example "every start state newRunsFixture copies".

No other member of the affected set is left wrong.

**Tool calls**
1. Searched the repository for the removed test and helper names, and for references to the changed landingshed files and the file-length ratchet; my context had no search outside the diff.
2. Searched `internal`, `cmd`, `pattern`, `PATTERN.md`, `docs/benchmarks` and `gate.yaml` for the queue test files and test names; my context had no readers of the test names outside the diff.
3. Confirmed that the tier0 tests the change description cites exist, and read the `newRunsFixture` doc; my context lacked those test files.
4. Read `runsHubStartStates`, `runsHubRegistrations` and `hubforge.CopyRegistered`; my context had not shown how registration and the start-state list relate.

I created no throwaway repositories.
