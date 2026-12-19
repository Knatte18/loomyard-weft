```yaml
lens: code-affected-set
outcome: reported
```

**Lens code-affected-set:** for each thing the diff changes, I looked for everything that reads, asserts or describes it, and checked whether the diff leaves any of them wrong. One member of that set is left wrong: the research study whose recommendation this change acts on.

**Per change, the set I found and whether it is covered**

- **Removed or renamed beamcli tests** (`TestDobbyRuns_PairAtItsOwnAnchor`, `TestDobbyLandings_CountsOnlyThisMachine`, `TestDobbyRuns_ReadsWhetherAPausedRunsWorkReachedItsParent`, `TestDobbyRuns_ReadsTheLandOutcome…`, `TestPairRunState_ReadsWhether…`) and the deleted `dobbyrelay_test.go`.
  - These names now appear only in dated measurement reports under `docs/research/speed/…` and `docs/research/turns/…`, plus the census section of `docs/research/test-git-call-sources.md:222`.
  - Measurement reports are exempt. Covered.
- **Removed template registrations** (`beamRunHub`, `pushedPairHubRegistration`, `runsHubRegistrations`/`runsHubStartStates`, `pairWithLocalWork`, `newHandOverHub`/`addHandOverFixture`/`wireHandOverFixture`, `addPairWithLocalWork`).
  - Nothing in `internal/` refers to them any more. Covered.
- **The commit message claim "so two templates go"** (44b6fcb89).
  - Checked against the base tree: in beamcli, `beamRunHub` (1 user) and the `Shape{Anchor:".", Pairs:[TemplatePairSlug]}` shape (1 user) now have no users.
  - The anchor-only shape is still copied by the 9 + 1 sites that remain. The claim holds. Covered.
- **The commit message claim "Two hub template builds fewer per test binary"** (06b9318e0).
  - `pushedPairHubRegistration` and the one runs start state are both gone. Covered.
- **`newRunsFixture` lost its `worked` parameter.**
  - Its callers, `landlocally_integration_test.go:127` and `parentpush_integration_test.go:264`, are updated. Covered.
  - Every slug they pass is in `queueRuns` (`finalize_queue_integration_test.go`), and the queue build's work commit matches `parentFixture.work` (`landlocally_integration_test.go:52`). Covered.
- **The `"four"` → `"fourth"` rename in the loomcli landing and parent push flows.**
  - No `"four"` literal is left in loomcli tests. Covered.
- **`writeLocalBattenRecord` now writes `CurrentProducer: "Land"`.**
  - All its callers (the owed-commits, inside-the-pair and stale-tracking-ref steps, `handover_integration_test.go:215,494,526`) are updated.
  - No production code in hand-over branches on the Land row. `followup.go:40`'s `BattenFollowUp` reads Land, but the hand-over path does not call it. Covered.
- **The `primedPair` template** is reused by `orphanHub` (`leftover_integration_test.go:75`) and `TestPushRun_StopsShortOfAHeldRecordsCommit` (`handover_integration_test.go:341`). Covered; whether those tests still prove the same thing belongs to other lenses.
- **PATTERN entries this change touches.** No PATTERN changes are declared, and `PATTERN.md` is untouched.
  - `PATTERN-test-isolation`: covered. Hub fixtures still come through `hubforge`, and `tiergate.Require` stays.
  - `PATTERN-research-preamble`: **not covered** (finding 1).
- **Commit message trailers.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers to check.

**Findings**

1. **BLOCKING · class `consistency` · `docs/research/test-git-call-sources.md` (preamble `outcome`) and `docs/research/README.md:600` (index entry).**
   - **Summary:** this change acts on the study's recommendation to restructure the fixtures and fold the tests of `internal/pairteardown`, `internal/beamcli` and `internal/loomcli`, but updates neither the study's preamble nor its index entry.
   - **Rule:** `pattern/PATTERN-research-preamble.md` says: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
   - **Evidence:** `test-git-call-sources.md:3-45` has `status: open`. Its outcome already records each earlier task of this kind with its before and after figures, such as `battencli-broad-flow-tests`, `boardengine-broad-flow-tests` and `fabriccli-broad-flow-tests`.
   - **Evidence:** the study covers `internal/beamcli` at line 216 onward. Its heaviest tests listed there, `TestDobbyRuns_ReadsTheLandOutcome…` and `TestDobbyRuns_ReadsWhetherAPausedRunsWorkReachedItsParent`, are the ones this diff folds.
   - **Evidence:** the README index entry at line 600 repeats that outcome. The diff (`git diff --stat`) touches no file under `docs/`.
   - **Fix:** append this task's acted-on clause, with the figures from the change description, to the preamble's `outcome` and to the index entry's Outcome line. Leave `status` at `open`, since the rest stays open.

No throwaway repositories were created.

Tool calls:
1. Searched the repository for the removed test names, template keys and helpers, because my context only held the changed files and not their mentions in docs.
2. Read `test-git-call-sources.md`'s preamble and beamcli section, and its README and census references, to see whether the study a hit pointed to was a measurement report or an open study.
3. Read `pattern/PATTERN-research-preamble.md` and the preambles of `git-call-census.md` and `test-git-call-sources.md`, because that background file was not in the reading manifest.
4. Counted the hub template copies in beamcli on the base tree and now, plus the README index entry, to check the "two templates go" claim and the index outcome.
