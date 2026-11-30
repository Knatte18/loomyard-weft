```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the goal points and Added after Discussion entries it builds, and each of those back to its changes.

**Per change**
- **C1:** recipe row `realign_cap_setting` and the rewritten comment (`contracts/recipes/jacquard-recipe.yaml`). Traces to D7's cap and the Goal's steps 5–8.
- **C2:** ahead-align stencil and its registration (`contracts/stencils/landing/landing-template-ahead-align.md`, `contracts/stencils/stencils.go`). Traces to Delivers: "the ahead-align fixer stencil".
- **C3:** `docs/overview.md` paragraph. Forced by C11 and C7, since the overview doc describes Dependency-Await.
- **C4:** `internal/battencli/wire_seams_test.go`, `internal/loomcli/wiring_seams_test.go`, `internal/testkit/envkit/envkit.go`. Forced by C11's new seams.
- **C5:** `driftengine` Recapture, the `startMainCapture` extraction, `CheckMainCapture`, `deferAdmitted` and `doc.go`, with their tests. Traces to the Goal's step-4 point: CheckMainCapture, deferAdmitted, the Drift-Baseline start, the Drift-Await wait, no second capture, and the CaptureHaltPrefix Stuck.
- **C6:** `fabricengine` `LandingCommitsBetween` and its tier-1 test. Traces to D7: "the merged range with each recorded dependency's landing commits".
- **C7:** `landingshed` `aheadalign.go`, `FixerModeAheadAlign` and `doc.go`, with tests. Traces to Delivers: the fixer mode, the attempts record keyed on Dependency-Await, the inputs, the one tolerant parser, and Go's check.
- **C8:** `loomcli` `decisionByAheadAlign`, the `aheadAlign` input, the `newDecisionDeps` extraction and `recordAheadAlignEntries`, with tests. Traces to D7: recording through the add verb's writer under the label, admitted in-process only. The `newDecisionDeps` extraction is forced by that call.
- **C9:** `loomengine` `realign_cap` key, default 8 and the below-1 refusal by key name, with a test row. Traces to D7 and Delivers.
- **C10:** `internal/loomrecipe/blockrecipes_test.go`. Forced by C1.
- **C11:** `loomshed` `realign`, `reAlignPlan`, `recordEntries`, `route`, `reroute`, the step-1 amendment check, `RealignedTitles` and `PlanGateFindings`, with tests. Traces to the Goal's steps 5–8 (replacing the interim Done), the marks, the reroute, the over-cap Stuck and the round-3 added entry's second requirement.
- **C12:** `shedrecipe` `fillRealignSeams`, `realignCap`, `renderLandingCommits`, `doc.go` and the `Env` comment, with tests. Traces to D7 and to D5 steps 4–6 wiring. The move of `TestDependencyAwaitEntry_WritesTheMergeRecordAnew` to the Ahead-Await row is forced by C11.
- **C13:** `shuttleparity` seat table `buildAheadAlign`. Forced by C7's new seat table under PATTERN-engine-parity.
- **C14:** `cardsSentence` appends `Cards: …` to every recorded decision (`internal/loomshed/dependencyawait.go`, `recordEntries`). Traced to no decision; see F1.

**Per decision**
- **Goal, step 4 (re-capture):** C5, plus C12's Recapture seam and C11's call to it.
- **Goal, steps 5–8 (replacing the interim Done):** C11, C12, C1.
- **Goal, every D7 bullet / Delivers:** C2, C6, C7, C8, C9, C11, C12. "The tier1 tests the criteria name" are written at tier 0. PATTERN-test-speed's lowest-tier rule governs that, so it is no scope finding here; criterion coverage belongs to the code-tests lens.
- **Added entry (parent, 2026-11-29), "Not for now" cuts nothing:** asks for no code change; none needed.
- **Added entry (arbiter, 2026-11-29), "Not for now" cuts nothing:** asks for no code change; none needed.
- **Added entry (arbiter, round 3), second requirement:** C11's `route` Stuck names `decision add --amends-plan` then resume, or goto Plan-Write, and no goto to Plan-Burler-Review. Built. The first requirement (D2's snapshot wait) is outside this part's Goal ("the second requirement" only), so it needs no change here.

**Findings**
- **F1** — severity LOW, class `scope`, location `internal/loomshed/dependencyawait.go` (`recordEntries`, `cardsSentence`). Go appends a `Cards: &lt;slugs&gt;.` or `Cards: none named; …` sentence to the decision text of every ahead-align entry it records. No goal point or D7 bullet asks Go to change the fixer's proposed decision text: D7 says Go "records each entry through `lym loom decision add`'s writer". The summary lists it as a design decision of its own ("The recorded decision text names its cards"), and no `Pattern-Departure:` trailer covers it. Evidence: diff 012 lines 276 and 382–389; `_lym/landing/summary.md` "Design decisions" bullet; decision record D7 line 140.

No tool calls made.
