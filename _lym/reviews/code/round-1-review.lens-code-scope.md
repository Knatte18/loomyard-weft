```yaml
lens: code-scope
outcome: reported
```

Restating my task: the code-scope lens. I trace each change in the diff to the board entry's goal points and to the record's Added after Discussion entries, then flag any change no decision asks for and any decision no change builds.

## Decisions (goal points of the amended board entry, then the Added after Discussion entries)

- **G1 Takes:** consumes plan-ahead-check's record, parser, snapshots, `ahead_of` setter and row names. It is an input, so there is nothing to build.
  - Built by the C10 and C16–C18 uses.
- **G2 D2:** park at Ahead-Await on a wait verdict.
  - Built by C1 and C17.
- **G3 D2:** refuse a goto to Ahead-Check once the code branch holds a commit of its own, with the way forward of a goto to Plan-Write or a later row.
  - Built by C11.
- **G4 D2 / round-3 requirement 1:** a run yielding on an unapproved snapshot is re-called past `respawnCap`, with a test reaching the wait verdict past that count.
  - Built by C3 and C16, with the test in C22.
- **G5 D3, every bullet:** Done at once when the record is absent, ahead or settled; park on wait while a dependency is pending; merge; mark merged and settled; set the aligned tip; clear `ahead_of`; no fixer; go on to Drift-Baseline.
  - Built by C1, C8 and C17.
- **G6 D5:** the DependencyAwait engine.
  - Built by C17, C21 and C14.
- **G7 D5:** the Dependency-Await row between Plan-Bouncer's Done and Drift-Await, registered in the map, with `on_reroute: Plan-Burler-Review`.
  - Built by C1 and C21.
- **G8 D5 step 1:**
  - Built only in part by C17. See findings F1 and F2.
- **G9 D5 step 2's park:**
  - Built by C17 and C10 (`pendingDependencies`).
- **G10 D5 step 3 whole:** park-mark clear committed alone first; catch-up from origin; `parentMergeTip` with `takeOwedLocal` off; ancestor check with its three Stuck kinds; the merge step alone; the merge record and merged tip mark.
  - Built by C7, C13 and C17.
  - The catch-up comes from `parentMergeTip`'s `ReadParentTips(true)` fetch (`internal/landingshed/parentalign.go:254`).
- **G11 D5 step 4:** only the branch-point rule, in `pairMergeBase` and `gitFacts`.
  - Built by C6, C9 and C12.
- **G12 D6 park mark, first bullet:** committed before the yield unless the committed HEAD holds it, plus the clears at D3's merge and D5 step 3.
  - Built by C16 (`Parked` becomes the row name), C17, C18 and C10 (`CommittedRecord`/`CommitRecord`).
- **G13:** until dependency-await-realign lands, Dependency-Await after step 3 marks the record merged and settled, sets the aligned tip and is Done.
  - Built by C17.
- **G14 Delivers:** the tier1 tests the two criteria name, the merge's three Stuck rows at Ahead-Await included.
  - Built in part by C22. See finding F3.
- **G15 Exports:** the engine seams, the committed park mark and the exported merge step.
  - Built by C17, C10 and C7.
- **A1 (parent) and A2 (arbiter), "Not for now cuts nothing":** they ask for no code.
  - Nothing to build; none needed.
- **A3 (arbiter, round 3):** its first requirement is G4, which is built.
  - Its second requirement (`settledSegmentGuard` and D5 step 8's Stuck) is outside this entry's Goal, which takes "the first requirement" only.
  - Nothing builds it, and nothing is owed.

## Changes, each with what it traces to

- **C1** `contracts/recipes/jacquard-recipe.yaml`: the two rows, Ahead-Check's `on_done`, Plan-Bouncer's `on_done`, and the header lists.
  - Traces to G2, G5, G7.
- **C2** `docs/overview.md`: the paragraph on the rows.
  - Forced by C1 and C17 (doc).
- **C3** `battenshed` `InnerRunDeps.ChildProgress`, `progressTime` and the respawn reset; `battencli/wire.go` wiring it to the plan-ahead record.
  - Traces to G4.
- **C4** `battencli/overview_test.go` stage renumbering.
  - Forced by C1.
- **C5** the seam lists: `intentionallyNil` and the `//lym:seam` lines in the `battencli`, `loomcli` and `envkit` tests.
  - Forced by C3, C10 and C21.
- **C6** `driftcli/wiring.go` `gitFacts` reads `landingshed.BranchPoint`.
  - Traces to G11.
- **C7** `landingshed` `MergeParent`, `headAheadReason`, `owedLandingWayForward`, `Deps.OwedPushWayForward` and the `doc.go` paragraph.
  - Traces to G10 and G15.
- **C8** `landingshed.SetAlignedTip`.
  - Traces to G5 and G13.
- **C9** `landingshed.BranchPoint`.
  - Traces to G11.
- **C10** `loomcli/aheadwiring.go`: `dependencyAwaitDeps`, `pendingDependencies`, and the `aheadOfSetter` extraction.
  - Traces to G6, G9 and G12; the extraction is forced by its second user.
- **C11** `aheadCheckGotoGuard`, `codeBranchHoldsOwnCommit`, and the composition in `settledguard.go`.
  - Traces to G3.
- **C12** the `darnwiring.go` split into `pairMergeBase`/`parentMergeBase`, plus the `subjects.go` `taskMergeBase` fallback.
  - Traces to G11; the `subjects.go` edit is forced to keep `taskMergeBase` unchanged.
- **C13** `landingdeps.go`: the `OwedPushWayForward` wiring and the `parentFailedPushWayForward(parent, owed)` generalisation.
  - Traces to G10 (the owed-landing kind's way forward).
- **C14** `loomcli/wiring.go` fills `Env.DependencyAwait`.
  - Traces to G6.
- **C15** the `loomrecipe` tests: blocks, progress, entry numbers, past-approval, sequence and shape.
  - Forced by C1.
- **C16** `loomshed/aheadcheck.go`: `LastYield` and the `awaitApproval` rewrite on each yield, which serve G4; `Parked` changed from bool to string, which serves G12 ("naming the row").
  - Traces to G4 and G12.
- **C17** `loomshed/dependencyawait.go`, the `loomshed.go` names and the `doc.go` paragraph.
  - Traces to G2, G5, G6, G8, G9, G10, G12 and G13.
- **C18** `ParsePlanAhead` and the `pattern/PATTERN-sole-parsers.md` line.
  - Traces to G12; the PATTERN line is forced by PATTERN-sole-parsers.
- **C19** the `interruptpolicy.go` entries and the `reportengine/timingspans.go` phases.
  - Forced by C1 (every table that enumerates rows).
- **C20** `shedbuild` and `shedrecipe` conformance, the fixtures, `registry_test`, and `envkit` `FullEnv`.
  - Forced by C3 and C21.
- **C21** the `shedrecipe` `dependencyAwaitEntry`, the registry row, the `Env.DependencyAwait` field and the `doc.go` paragraph.
  - Traces to G6 and G7.
- **C22** the tests:
  - `aheadawait_integration_test.go`, `dependencyawait_test.go`, `parentmerge_test.go` and the `innerrun_respawncap_test.go` additions trace to G14 and G4.
  - The `aheadcheck_test.go` edit is forced by C16.

No change is unrequested scope: every hunk traces to a goal point or is forced by one that does.

## Findings

**F1 — MEDIUM, scope.** Location: `internal/loomshed/dependencyawait.go:188-190`. With no plan-ahead record, the after-plan row is Done without clearing B's plan-ahead mark when it is still set. G8 (D5 step 1) asks for the clear.
- Evidence: `if !found { return shedengine.Done, ... }` (diff 009 lines 188–190).
- D5 step 1 reads: "With no plan-ahead record, or one marked settled while no plan amendment record exists, the row clears B's plan-ahead mark when it is still set and is Done" (`_bolt/decision-dependency-await-realign.md:31`).
- In practice this is narrow: Ahead-Check clears the mark when it removes the record, so a mark with no record is rare. That is why this sits at MEDIUM rather than higher.

**F2 — MEDIUM, scope.** Location: `internal/loomshed/dependencyawait.go:191-198`. G8 builds step 1, but on a settled record the after-plan row ignores the plan amendment record. It clears the mark and is Done even when an amendment record exists, where step 1 routes "to step 8's routing again".
- Evidence: the `record.Settled` branch reads no amendment record (diff 009 lines 191–198), against `_bolt/decision-dependency-await-realign.md:31-33`.
- The writer defers this to the routing work ("Step 1's branch for a settled record with a plan amendment record also comes with that routing", `_lym/landing/summary.md:69`).
- No Added after Discussion entry records that deferral, and the Goal takes "step 1" without carving it out.

**F3 — MEDIUM, scope.** Location: `internal/loomcli/aheadawait_integration_test.go`. G14 delivers "the tier1 tests the two criteria name". The D3 criterion asks that Drift-Baseline's capture after the merge "passes through the detached child as well as in this process", and no test drives the detached child.
- The writer's own description says so: "No test runs the detached `lym drift capture-child`" (`_lym/landing/summary.md:79-80`).
- The tier1 test checks only `pairMergeBase` and `CheckMainCapture` in process (diff 007 lines 288–297).
- The detached path goes through `gitFacts` (`internal/driftcli/wiring.go:133-134`), which only a tier0 rule test on `BranchPoint` covers.

**F4 — LOW, scope.** Location: `internal/loomcli/aheadawait_integration_test.go`. The D2 criterion's end-to-end chain is not driven at tier1 over a hub: Ahead-Check past `snapshot_wait_min` writing `wait`, then the run parking at Ahead-Await.
- The tier1 test seeds the wait verdict straight into the record (`a.seedRecord(loomshed.AheadVerdictWait)`, diff 007 line 229).
- The verdict side is tier0 only (`innerrun_respawncap_test.go`, diff 004 lines 207–271).
- Severity is LOW because each half is pinned on its own.

Tool calls: none. Everything I needed was already in the inherited context (diff pieces, decision record, the D5/D6 Sketch text, summary, code reads).
