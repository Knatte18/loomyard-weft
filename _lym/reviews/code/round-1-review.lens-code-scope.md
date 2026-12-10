```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points. The record has no `Added after Discussion` entries.

**Per change**

- **C1** `parentpush_integration_test.go`: four parallel flows, three scenarios cut, `newParentFixture` removed. Traces to G1 (the parent push split under D5) and G6 (the D2 fourth-kind step `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`). The fixture removal is forced by the split.
- **C2** `runpusher/parentpushread.go` with `DecideParentPushRead` and `StandingFailedPush`, its test, the `doc.go` lines, and the callers in `landingparentpush.go`. Traces to G3 (the owed-tip decision and failed-push record selection in runpusher); `doc.go` is forced.
- **C3** `loomcore/riskbudget.go`, its test, the `riskbudget.go` caller and the two cut hub steps. Traces to G4 (risk budget) and G5 (step cut).
- **C4** `loomcore/entrylabels.go`, its test, the `decision.go` caller and the cut `enhancement` label row. Traces to G4 (entry labels) and G5.
- **C5** `loomcore/treescope.go`, its test, the `darnwiring.go` caller and the cut no-commit pair step. Traces to G4 (tree scope) and G5.
- **C6** `loomcore/subjectpath.go`, its test and the `subjects.go` caller. Traces to G4 (subject paths). `subjects_integration_test.go` is left unchanged, and the change description justifies that.
- **C7** the `docs/research` README entry and report preamble. Traces to G7 (the git process count and the D10 update).

No change traces to nothing.

**Per Goal point**

- **G1** (the split, each flow at most 6 s, no shared backoff, D5's cuts made and every D5 staying step kept): built by C1. Partial, see finding 1.
- **G2** (`TestLocalLanding_FlowOverOneHub` under D2): no change. The change description judges every step a git effect or seam wiring. Steps such as `ATrailLandingWithNoRecordWaitsForTheOwedPushBeforeTheLock` drive Finalize through the real loomcli seams, so this meets D2's keep rule. No finding.
- **G3** (runpusher owed-tip and failed-push record functions with tier0 rows, called by `landingparentpush.go`): built by C2. `parentAheadByOwed` keeps its pure core in `fabriccore.OnlyTips`, which the entry's Takes line names as already pure. No finding.
- **G4** (loomcore functions, standard library only, with tier0 rows and called from loomcli): built by C3 through C6. Partial for the risk budget, see finding 2.
- **G5** (cut the hub steps whose rules moved): built by C3, C4 and C5. Nothing was cut in subjects, which is justified.
- **G6** (D2's fourth critical kind as a named step): built by C1.
- **G7** (git process count and D10 update): built by C7. The before figure was taken at `314b09edf`, and that commit differs from the base only under `docs/research`.

**Findings**

1. **BLOCKING, scope**, `internal/loomcli/parentpush_integration_test.go` (the removed `APrimeOwnedElsewhereRefusesUntilAdoptedAndPushed` and `ADroppedLandingUnderANewerOneRefusesUntilRebasedAndARemovedPairIsNotRecordedAgain`).
   - Summary: two cut scenarios held rules that no tier0 row holds, and no D3 extraction was made for them. D5 cuts only steps whose decision runpusher's decision table holds, and D2 needs a tier0 row for every cut decision.
   - The parent-owned gate is `if parentOwner != ""` in `pushParent` (`internal/runpusher/parent.go:534-538`), outside `decideParentPush`. `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` (`parent_decide_test.go:115-138`) pins only the refusal message. No other test sets the prime owned elsewhere: a grep for `Prime: true` or `lym adopt root` in runpusher and loomcli tests finds none.
   - The removed-pair rule is `prepareParent`'s skip of `entry.Dropped[run] != ""` (`parent.go:189`). No test file references `Dropped[`.
   - The change description's "To check by hand" admits that this loss "had no other test, and that loss is accepted". The record accepts no such loss.
   - The commit message of 5ca644427 says `TestDecideParentPush` and `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` "hold their decisions". That is not true for these two rules.
   - Fix: extract both rules into pure functions in `internal/runpusher` with tier0 rows (the parent-owned hold of the whole push, and the dropped or done run not recorded again). Or keep the two assertions in a kept flow step.
2. **MEDIUM, scope**, `internal/loomcore/riskbudget.go` and `internal/loomcli/riskbudget.go:49-104`.
   - Summary: the Goal asks for a loomcore pure function for "the recipe's risk budget from config". The diff moved only the unknown-profile refusal, the caps refusal and the hard-cap way forward.
   - The budget decision stays inline in `withRiskBudget` (`riskbudget.go:49-104`): a level naming no profile keeps `cfg`, a profile with no block for the recipe keeps `cfg`, and otherwise the block's caps are layered.
   - That decision is still tested only through the hub: `wantRiskBudget` rows in `TestWithRiskBudget_FollowsTheTaskChange` (`riskbudget_integration_test.go:~57-87`).
   - Fix: extract the choice among keeping the run's settings, refusing, and taking the block into a loomcore function with tier0 rows, called by `withRiskBudget`.

**Tool calls**

- I grepped `riskbudget_integration_test.go`'s remaining steps, gateslot's risk tests and `ApplyCodeProfile`'s signature. The context lacked which risk-budget rules stay hub-tested after the cut. Two greps ran in that one call.

I created no throwaway repositories.
