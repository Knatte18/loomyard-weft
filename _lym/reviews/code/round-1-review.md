---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/runpusher/parent.go#pushParent
    summary: Two cut parent push scenarios held rules that no tier0 row holds (the push held back whole while the parent is owned elsewhere, and a dropped run's landing not recorded again), so D2 and D3 are unmet and the commit message's claim that runpusher's tests hold their decisions is false
    fix: "In internal/runpusher, make two extractions and leave behaviour unchanged. (1) The gate at parent.go:534-545 in pushParent decides whether the parent push stops before the per-landing decision. While parentOwner is set, only parentOwnedRefusal is added and nothing is pushed. With no landings, the unrecorded blockers' refusals are added. Extract it into a pure function over the target, the parent owner, the push step, whether any landing stands and the unrecorded blockers. It returns the refusal and whether the pass stops there. Have pushParent call it, and keep the check ahead of the len(landings)==0 branch so the order is unchanged. Add tier0 rows beside TestDecideParentPush in parent_decide_test.go: a prime owned elsewhere with landings standing holds back every tip and records only the adopt-root refusal; a beam pair owned elsewhere does the same with its slug; a parent owned elsewhere with no landing gives the owned refusal alone; no owner and no landing gives the blockers' refusals. (2) The per-run skip `recorded || entry.Dropped[run] != \"\"` appears in both prepareParent (parent.go:187-191) and unrecordedBlockers (parent.go:476-480). Extract it into one pure function over a pushledger.Entry and a run name that reports whether the run's landing commit is already accounted for. Have both call it. Add tier0 rows for a recorded run, a dropped run and a run that is neither. Alternatively keep the removed assertion that a torn-down pair's dropped landing is not recorded again, as a step in TestParentPush_DroppedAndUnrecordedLandingsOnThePrime. Commit 5ca644427's message cannot be amended; these rows make its claim true."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcore/subjectpath.go:13
    summary: loomcore declares a second exported PlanOverviewFile beside runplan.PlanOverviewFile and copies planparser's card file pattern, against PATTERN-code-conventions' one named constant and PATTERN-sole-parsers' planparser as the plan format's sole parser
    fix: "Delete PlanOverviewFile and planCardFilePattern from internal/loomcore/subjectpath.go. Export a predicate from internal/planparser, for example IsTopLevelPlanFile(name string) bool, that reports name == overviewFileName || journalCardFileRe.MatchString(name) (restore.go:25, parse.go:33). Change PlanSubjectFiles to PlanSubjectFiles(names []string, isPlanFile func(string) bool) []string, which keeps the names isPlanFile accepts and sorts them. In internal/loomcli/subjects.go#hashPlanDirectory, pass planparser.IsTopLevelPlanFile, and compare against runplan.PlanOverviewFile (loomcli already imports internal/runplan, as decision.go does) where loomcore.PlanOverviewFile was used. In TestPlanSubjectFiles, pass a predicate built from literals in the test, so the test keeps asserting the ordering and the filtering by the predicate."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/loomcore/riskbudget_test.go#TestUnknownRiskProfile
    summary: TestUnknownRiskProfile and TestRiskCapsRefusal each give one refusal a test of its own in a loom package, against PATTERN-refusal-way-forward's rule that refusals are tested broadly and never one test per refusal
    fix: "In internal/loomcore/riskbudget_test.go, replace TestUnknownRiskProfile and TestRiskCapsRefusal with one table-driven test, for example TestRiskBudgetRefusals. Its rows are the states of a risk level's profile: a known profile whose block leaves the hard cap at or above the budget (no refusal), an unknown profile (UnknownRiskProfile's message), and a block that leaves the hard cap below the budget (RiskCapsRefusal's message). Each row asserts the refusal the state meets, keeping the exact expected strings the two tests assert today. TestRiskHardCapRaise may stay as it is or become rows of the same table. Unverified: that the merged rows still fail once either function is broken; this is a merge, not a loosening."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:11
    summary: The study preamble says four rules held only by hub tests moved to internal/loomcore, and the README entry calls them four hub-tested rules, but TestDocumentSubject already held the subject path classification at tier0, as the change description itself states
    fix: "In report.md's preamble line 11, replace `four rules held only by hub tests became pure functions in internal/loomcore` with `four rules of the lym loom verbs, three of them held only by hub tests, became pure functions in internal/loomcore`. In docs/research/README.md's entry, replace `four hub-tested rules to internal/loomcore` with `four lym loom verb rules to internal/loomcore`."
---

### [BLOCKING] Cut parent push scenarios leave two runpusher rules with no tier0 row

**Location:** `internal/runpusher/parent.go#pushParent`

**Issue:** D2 lets a decision step go only when a tier0 row in the owning package holds its rule.
D3 requires a pure function with tier0 rows for any cut step's rule that no tier0 row holds.
D5 cuts only steps "whose decision `internal/runpusher`'s parent-push decision table holds".
Two of the three removed scenarios held rules outside that table:

- `APrimeOwnedElsewhereRefusesUntilAdoptedAndPushed` held the gate `if parentOwner != ""` in `pushParent` (`parent.go:534-538`), which holds back the whole push before `decideParentPush` runs.
  `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` pins only the refusal's wording.
  No test in the repository now sets the parent owned elsewhere and checks that nothing is pushed.
  `PATTERN-owner-machine` makes this a critical guard.
- `ADroppedLandingUnderANewerOne…AndARemovedPairIsNotRecordedAgain` held `prepareParent`'s skip of a dropped run (`parent.go:189`).
  No test file references `Dropped`.

The change description's "To check by hand" says the second loss "is accepted", but the record accepts only the loss of real-git wiring proof, not of the rule itself.
Commit 5ca644427 claims `TestDecideParentPush` and `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` hold the decisions of all three cut scenarios.
That holds for the dropped landing under a newer one and for the beam parent's dropped landing, whose rows are `ABeamParentHoldsBackNoMoreThanADroppedLandingsCommit` and `TwoCandidatesBlockedByOneCauseRecordItOnce`.
It does not hold for these two rules.

### [BLOCKING] loomcore duplicates the plan overview constant and planparser's card pattern

**Location:** `internal/loomcore/subjectpath.go:13`

**Issue:** `loomcore.PlanOverviewFile` repeats `runplan.PlanOverviewFile` (`internal/runplan/fingerprint.go:26`).
`planCardFilePattern` repeats `planparser`'s `journalCardFileRe` (`internal/planparser/restore.go:25`).
`PATTERN-code-conventions` asks for one named constant, declared once.
`PATTERN-sole-parsers` makes `internal/planparser` the sole parser of the plan format.
Before this diff the copy was unexported in `internal/loomcli/subjects.go`.
The diff moves it into a new exported declaration in a second package.

### [BLOCKING] Risk budget refusals each get a test of their own

**Location:** `internal/loomcore/riskbudget_test.go#TestUnknownRiskProfile`

**Issue:** `PATTERN-refusal-way-forward` binds `internal/loom*`.
It says refusals are tested broadly, never one test per refusal, and that one table-driven test may reach many refusals (`contracts/specs/refusal-spec.md`, "Reaching tests").
`TestUnknownRiskProfile` and `TestRiskCapsRefusal` are each a top-level test of one refusal, and neither refusal guards anything critical or broke before.
This conflicts with D3, which asks for tier0 rows for these rules.
The constraint wins, and one table over the profile states satisfies both.

### [LOW] Study preamble overstates which rules were hub-only

**Location:** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:11`

**Issue:** The preamble says the four rules were "held only by hub tests", and commit 3241a83 says they were "tested only through a hub".
The change description states that `TestDocumentSubject`, a tier0 test in `internal/loomcli/subjects_test.go`, already covered the subject path classification.

## Focus verdicts

- `TestLocalLanding_FlowOverOneHub`: not a defect.
  Each step drives Finalize through loomcli's real seams over real paths (D2's seam-wiring keep), and D5 names no step of it to cut.
- The three removed parent push scenarios:
  - The dropped landing under a newer one: its refusal is held by `TestDecideParentPush`'s dropped rows, and its git effect by the kept dropped-landing step, which asserts the dropped tip in the way forward and the settle after the reset.
  - The beam parent's refusal: held by `ABeamParentHoldsBackNoMoreThanADroppedLandingsCommit`; the wording of the beam's push step falls under D5's accepted loss.
  - The prime owned elsewhere, and the removed pair not recorded again: F1.
- The four split flows: every step D5 names as staying is present.
  `doneRun` set from the first scenario is done, and origin holds its tip, so the later scenarios still check what their names say.
  The beam member flow checks the beam's own key and the push through its target.
- runpusher: `DecideParentPushRead` and `StandingFailedPush` keep behaviour.
  Their rows use literals, and would fail if the owed-tip test or the branch matching broke.
  The ahead-by-owed judgement stays in `fabriccore.OnlyTips`, which the entry names as its existing pure core.
- loomcore: behaviour is unchanged and only the standard library is imported.
  F2 and F3 cover the constraint breaches.
- The cut hub steps:
  - The unknown profile, the caps below the budget and the enhancement label each moved to a tier0 row.
  - The empty-diff decision of the pair with no commit is held by `darnengine`'s `TestTreeScopedTargets` row "an empty path list is scoped with no targets", together with `TreeScopeNothing`'s row.
  - `subjects_integration_test.go` has no step that tests path classification, so it holds none to cut.
- Docs: the before figure at `314b09edf` is sound, since that commit differs from the base only under `docs/research`.
  The figures match the change description, the ranks claimed follow D10, and F4 covers the one overstated claim.

## Rejected

- code-scope's MEDIUM that the risk budget itself was not moved to loomcore: the level-to-profile choice is tier0-tested in `internal/gateslot/config_test.go`, and the layering by `loomengine.ApplyCodeProfile` is tier0-tested by `TestApplyCodeProfile`. What stayed only hub-tested was the refusals and the way forward, and those moved.
- code-affected-set's MEDIUM on the claim in commit 5ca644427: a duplicate of F1, which covers the claim.
