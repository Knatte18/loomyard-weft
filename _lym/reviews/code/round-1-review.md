---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/battencli/dobbyruns_integration_test.go:222
    summary: "The Goal and the measurement entry ask to restructure internal/battencli (group tests by hub, fold repeated verb runs), but the diff only moves two catch-up tests onto one template, a fall of 45 of 9,345 git processes, and gives no reason why the rest stays."
    fix: "Restructure internal/battencli as the Goal asks. Group the tests that build the same hub, and fold repeated verb runs into fewer broad tests. Start from the tests the study names as heaviest on the code side, and from the per-test builds the before census shows: TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn (292 fixture git, dobbyruns_integration_test.go:222-232, five AddPair calls on one copy), TestBeamLanding_ReachesWorktreeCreateSkip (126, beamland_integration_test.go:32-45), TestReviewTask_PairStandsWhileOriginHoldsTheBranch (30) and TestNoticesReachDriversParent (21), plus the TestBattenIntegration_Rows subtests and TestWorktreeCreate_ForksFromTheBeam (docs/research/test-git-call-sources.md:142-153). Unverified: whether any of them holds verb runs that can be folded, or a start state another test shares; I did not read those tests' bodies. For each test you leave as it is, add a row to the change description saying why it stays, with its census count, as the fabriccli table does. Then update the study's outcome and its index entry so they say what was and was not done for battencli."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:637
    summary: "The Goal's fold of repeated verb runs is built in fabriccli only by the two dropped hub-restore runs; the code-heavy scenarios the study names are not folded, and the description does not say so."
    fix: "Either fold the repeated verb runs in fabriccli's code-heavy scenarios that the study names (docs/research/test-git-call-sources.md:178-190): TestCommand_AdoptRemoteWeftScenario (405 code git), TestCommand_HubMutationScenario (393) and TestCommand_AddAndReconcileOverOneHub (368). Or, under the fabriccli bullet of the description's What changes section, state per scenario why its verb runs stay. Unverified: whether those scenarios repeat a verb run that a single run could cover; I did not trace their step lists."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabriccli/hubmutation_integration_test.go:136
    summary: "The push-and-unwire step no longer runs remove on the pair after unwire --apply, so the exit-0 check of removing an unwired pair is gone. No other test holds it, and no Loosened-Check trailer names it."
    fix: "At the end of PushAndUnwireATaskPair, after the unwire --apply assertions, run `runFabric(t, h.PrimeWorktree(), \"remove\", slug)` on the step's own copy and t.Fatalf on a non-zero exit, as the base step did. The `add` exit-0 check needs no restore: AddLeftoverWarpIsBarePreflightError's first add still holds it. The alternative is to keep the drop and add a new commit whose Loosened-Check trailer names the dropped remove check and a measured cause. The cause would be the step's git count in .scratch/census-fabriccli-before.jsonl against .scratch/census-fabriccli-final.jsonl. Unverified: that the restored check fails once remove of an unwired pair is broken."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/test-git-call-sources.md:16
    summary: "The study's outcome, and the matching index entry in docs/research/README.md, name only battencli's code-under-test share as left open. That reads as if fabriccli's were done, but the diff did not restructure fabriccli's code side either."
    fix: "In the preamble's outcome (docs/research/test-git-call-sources.md:16-19) and the identical index entry in docs/research/README.md, state that the code-under-test share is not restructured in either package. Name both `internal/battencli` and `internal/fabriccli` in the closing clause and keep `status: open`. Unless F1 and F2 change what the diff does, also say that battencli got only the two catch-up tests."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/anchor_integration_test.go:5
    summary: "The file header and the TestCommand_Anchor doc comment still describe the pair moves as running on one shared hub whose prime tracks and pushes sub/. Each pair-move step now copies its own hub, with sub/ tracked unpushed on the pair's warp."
    fix: "Reword the file header's sentences at anchor_integration_test.go:5-6 to say that the prime-move hubs track sub/ on the prime and push it before any second clone, and that the pair-move hubs track sub/ on the pair's warp. Reword TestCommand_Anchor's doc (lines 141-143): the pairs move, the child fork and the killed-move resume each run on a hub of their own, not on one."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/removelanding_integration_test.go:470
    summary: "The TestCommand_RemoveScenario doc says each step runs over its own copy of a hub, but the settling step and the owed-landing step share owedHub."
    fix: "Change the doc's first line to: TestCommand_RemoveScenario drives `lym fabric remove` and the pair teardown over copies of landedPairHub. Add one line saying the settling of a gone pair's record and the owed landing's refusals share one copy, and every other step copies its own."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:689
    summary: "The design decisions quote cost figures (a copy about 21 git processes, a pair about 65, a template build about 127) and derive a three-copy rule from them, but name no source."
    fix: "Name where each figure comes from, such as the fabriccli census on the base tree and which places in it give each figure. If no run gave them, drop the figures and state the rule without them."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/hubmutation_integration_test.go:2
    summary: "Two file headers still say the scenario runs against one real hub, but one step of each now copies its own."
    fix: "In hubmutation_integration_test.go:2, and in the header line of mergescenario_integration_test.go:2 that says end-to-end against one real hubforge hub, say that every step but one shares one hub and that the remaining step copies its own."
---

### [BLOCKING] battencli is not restructured as the Goal and the measurement entry ask

**Location:** internal/battencli/dobbyruns_integration_test.go:222

**Issue:** The Goal asks each of the two packages to be restructured: group tests by the hub they need, and fold repeated verb runs into a few broad tests.
The first Added-after-Discussion entry keeps that for battencli and drops only its numeric target: battencli gets no target, but "restructure it".
The diff's battencli change is one template copied by two catch-up tests, and the measured fall is 45 of 9,345.
The before census, run through the run's own `.scratch/builds.py`, gives the remaining per-test builds as follows; the diff touches only the two catch-up tests:

- `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn`: 292
- `TestBeamLanding_ReachesWorktreeCreateSkip`: 126
- the two catch-up tests: 98 and 80
- `TestReviewTask_PairStandsWhileOriginHoldsTheBranch`: 30
- `TestNoticesReachDriversParent`: 21

No verb run is folded, and the code-under-test share that motivated the task stays as it was.
The change description gives no reason why the other tests stay.
The study's outcome records the gap as "not restructured and stays open", but no entry or ruling in the record narrows battencli's scope.

### [MEDIUM] fabriccli's code-heavy scenarios are not folded, and the description does not say so

**Location:** _lym/landing/summary.md:637

**Issue:** For fabriccli, the only verb runs the diff drops are the push-and-unwire step's `add` and `remove`, which only restored the shared hub.
The study names the package's code-heavy scenarios: `TestCommand_AdoptRemoteWeftScenario`, `TestCommand_HubMutationScenario` and `TestCommand_AddAndReconcileOverOneHub`.
None is folded, and the description does not name that as left undone.
The target is met through hub sharing, so this is MEDIUM rather than BLOCKING.

### [MEDIUM] Removal of an unwired pair lost its only check

**Location:** internal/fabriccli/hubmutation_integration_test.go:136

**Issue:** The base step ended with `remove` of a pair it had just unwired, and required exit 0.
The diff drops that run because the copied hub no longer needs to be restored.
That also drops the only test of removing a pair after `unwire --apply`.
`unwire` appears in no other integration test of the package, and the range carries no `Loosened-Check:` trailer.
The dropped `add` check is still held: `AddLeftoverWarpIsBarePreflightError` runs `add` from the prime and requires exit 0.

### [LOW] The study's outcome reads as if fabriccli's code side were done

**Location:** docs/research/test-git-call-sources.md:16

**Issue:** The outcome closes with "the code-under-test share of `internal/battencli` is not restructured and stays open".
The study's recommendation for both packages was a code-side restructure (lines 237-241).
Naming only battencli as still open implies fabriccli's code side was restructured, which the diff did not do.
The index entry in `docs/research/README.md` carries the same text.

### [LOW] The anchor test's header and doc still describe one shared, sub/-tracking prime for the pair moves

**Location:** internal/fabriccli/anchor_integration_test.go:5

**Issue:** The header says a hub's prime warp tracks sub/ and pushes it, "That makes sub a directory git tracks in every checkout".
The `TestCommand_Anchor` doc says "On one, pairs move, a child forks across its parent's move and a killed move is resumed".
Both describe the old setup.
`newAnchorPairHub` commits sub/ on the pair's warp, unpushed, and each step copies its own hub.
The steps themselves still exercise what their names claim:
the killed-move setup is weft-only;
the child forks from the parent's local HEAD (`fabricengine/addparent.go:49-68`), so it carries sub/;
and the merge assertions are unchanged.

### [LOW] TestCommand_RemoveScenario's doc contradicts its shared first copy

**Location:** internal/fabriccli/removelanding_integration_test.go:470

**Issue:** The doc says "each step over its own copy of a hub".
The body's comment, and its code, share `owedHub` between the gone-pending settling and the owed landing's refusals.

### [LOW] The description's cost figures have no stated source

**Location:** _lym/landing/summary.md:689

**Issue:** "A copy costs about 21 git processes, a pair about 65 and a registered template's build about 127" is the ground for the rule that a template needs at least three copies.
The description names no run or census those figures come from.

### [NIT] Two scenario file headers still say "one real hub"

**Location:** internal/fabriccli/hubmutation_integration_test.go:2

**Issue:** Each test's doc comment now names the step that copies its own hub.
The file headers of `hubmutation_integration_test.go` and `mergescenario_integration_test.go` still describe a single hub.

## Rejected

- Target accounting, focus 1: no defect.
  The D7 rule of hubforge-batten-beam-board-fab, which the measurement entry adopts, defines "the rest from per-test census counts" as the git calls that tests still building their own hub spend, each from one census of the after tree.
  So the measured fall plus those named calls is the stated test.
  The figures pass it: 321 is at least 250, and 321 + 363 = 684 is at least 500.
  Running `.scratch/builds.py` over `census-fabriccli-final.jsonl` reproduces each of the six counts and the total of 363.
- The "why it stays" reasons, focus 3: no defect.
  Each matches its test: `CloneSecond` at hubpull:95 and at anchor:304, `NewOneRepoHub` at reconcile_missingbolt:49, `AddPair` after the config seeding at cleanhub:341, the child fork at anchor:253, and `AddPairWith` with `SkipPush` at addreconcile:85.
- RemoveScenario starting states, focus 5: no defect.
  Each step's start state matches what the old shared hub gave it, or differs only in pairs it does not assert on.
  `FABRIC_SKIP_PUSH` cannot reach the template build, because `AddPair` passes explicit `SyncOptions`.
  No assertion now passes trivially (code-correctness lens).
- `newAnchorPairHub`'s trace-sink handling, focus 4: no defect.
  Its cleanup order matches `newAnchorCLIHub`'s: the read lock, then the copy's temp dir, then the sink reset.
  The plain `push` and `unwire` in the hub-mutation step's own copy set no sink.
- Measured figures, focus 7: no defect.
  The last test-changing commit is 17:25:36, the after run was measured at 17:27:20, and the final census file was written at 17:28.
  The 17:29 commit changes only docs.
  The description, the study and the index entry give the same figures.
- Task slugs named in the study's outcome: not flagged.
  The study's preamble convention names the acting change by its slug, and this repository holds that convention itself.
