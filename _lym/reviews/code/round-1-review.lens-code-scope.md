```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points and the Added-after-Discussion entries.

**Decisions**
- G1: restructure each package's tests after `internal/loomcli`'s pattern, grouping tests by the hub they need, in both `internal/battencli` and `internal/fabriccli`.
- G2: fold repeated verb runs into a few broad tests, in each package.
- G3: count again with costkit's `-costkit.git-census` flags.
- G4: plan it in steps, one package at a time.
- G5: the operator decision that the census flags stay.
- G6: fabriccli's target. Reorder or split the single-test scenarios (`TestCommand_RemoveScenario` and the anchor pair-move group) so they share hubs, and reach the D7 fall.
- A1 (Added after Discussion): the measurement calls and targets. fabriccli must fall 500, at least 250 of it measured. battencli has no target, but the entry says "restructure it" and report its before and after figures.
- A2 (Added after Discussion): the after run is on the final tree.

**Per change**
- C1: the `landedPairHub` template, `copyLandedPairHub`, `seedLandedEntry`, `requireRemoveRefused`, and `TestCommand_RemoveScenario` split into steps that each copy the template (`removelanding_integration_test.go`, `hubtemplates_integration_test.go`). Traces to G6 and G1.
- C2: `TestInstallRequiredSeams`, the merge scenario's target-pair step and the anchor pair-move steps now copy the one-pair shape; adds `newAnchorPairHub`. Traces to G6 and G1.
- C3: the hub-mutation push-and-unwire step copies its own one-pair hub and drops its `add` and `remove` verb runs. Traces to G1 and G2.
- C4: battencli's `oneRepositoryHub` template and the two catch-up tests that now copy it. Traces to G1 and A1 for battencli.
- C5: the study's preamble outcome and its index entry in `docs/research/README.md`. This edit is forced: PATTERN-research-preamble requires it of a change that acts on the study. It reports G3 and A1.
- No change lacks a decision, and no `Pattern-Departure:` trailer is needed.

**Per decision**
- G1: built by C1–C4. For battencli it is only partly built; see finding 1.
- G2: in fabriccli, built only by C3's two dropped verb runs. In battencli, no change builds it.
- G3, A1 and A2: built by measurement outside the diff, reported in `_lym/landing/summary.md`. C5 records the figures.
- G4: process, not visible in the diff. The commits are split per package. No finding.
- G5: no change needed.
- G6: built by C1 and C2.

**Findings**

1. BLOCKING · scope · `internal/battencli`
   - Summary: A1 says to "restructure it" and G1/G2 apply to battencli, but the diff moves only two catch-up tests onto one template. That is a fall of 45 of 9,345, and no verb run is folded.
   - Left untouched:
     - the largest per-test builds in the before census: `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` (292), `TestBeamLanding_ReachesWorktreeCreateSkip` (126), `TestReviewTask_PairStandsWhileOriginHoldsTheBranch` (30) and `TestNoticesReachDriversParent` (21);
     - the code-under-test share that the Goal's Seen section names as the reason for the task.
   - No ruling or added entry narrows battencli's scope, and the summary gives no reason these tests stay as they are.
   - The study outcome even records the share as "not restructured and stays open".
   - Evidence: `internal/battencli/dobbyruns_integration_test.go:222-232`, `internal/battencli/beamland_integration_test.go:32-45`, `docs/research/test-git-call-sources.md:19`, the decision record's first Added-after-Discussion entry, and `.scratch/census-battencli-before.jsonl` run through `builds.py`.
   - Fix: restructure battencli's tests by grouping shared hubs and folding repeated verb runs, or get a parent ruling that narrows battencli's scope.

2. MEDIUM · scope · `internal/fabriccli`
   - Summary: G2 is only partly built for fabriccli. The only verb runs dropped are the two hub-restore runs in the push-and-unwire step.
   - The study names the package's heavy code-side tests: `TestCommand_AdoptRemoteWeftScenario` (405 code git), `TestCommand_HubMutationScenario` (393) and `TestCommand_AddAndReconcileOverOneHub` (368). None of them is folded or consolidated.
   - The summary's "What changes" section does not name this gap either.
   - Evidence: `docs/research/test-git-call-sources.md:178-190`, `internal/fabriccli/hubmutation_integration_test.go:86-139`, and the Goal's Idea section.
   - Fix: fold the repeated verb runs in those scenarios, or state in the change description why none can be folded and get a parent ruling.

I made no tool calls and created no throwaway repositories.
