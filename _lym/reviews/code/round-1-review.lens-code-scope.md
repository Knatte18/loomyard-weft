```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to a Goal point of the decision record, and each Goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, and no plan exists. Its Goal points are:
- **G1:** when a verify step of the run's own ends budget-only with `BudgetBaselinesBehind` set, the run merges the parent branch and runs the gate again before it halts.
- **G2:** halt as today when the finding still stands after the merge.
- **G3:** halt as today when the merge does not succeed.
- **G4:** the earlier design decision stands: the gate does not merge, and does not judge against the merge base's baseline.

**Changes and the decision each traces to:**
- **C1** (`internal/landingshed/parentmerge.go`, `doc.go`): `MergeParentIntoWork`, with `commitStatusAndPickTip` and `mergeTipIn` split out of `MergeParent`. Traces to G1, as the merge the run carries out. The refactor of `MergeParent` is forced by the shared tail.
- **C2** (`internal/landingshed/parentmerge.go:175-177`, commit f412f3c): a paused parent lock wait returned as a reason alone. Traces to G3, halting on a merge that did not happen.
- **C3** (`internal/loomshed/verifygate.go`, `doc.go`): the `ParentMerge` type, `mergeParentForBaselines`, the `arrive(mayMerge)` merge and second arrival, and the refused or unchanged-tree terminal halt. Traces to G1, G2 and G3.
- **C4** (`internal/shedrecipe/entries_gate.go:314-321`): the verify gate is wired to `MergeParentIntoWork` over `env.Landing` when a parent branch is named. Traces to G1. Through `resolvePlainGateClosure` this also reaches the `HardenFix` verify gate (`entries_harden.go:90`), which is still a verify step of a run, so it is licensed.
- **C5** (`entries_gatefixer.go:191`, the `NewVerifyGate` call sites in the loomshed and webstercli tests): the new `mergeParent` argument, nil in each. Forced by C3.
- **C6** (`verifygate_integration_test.go`, the new subtest): the refused merge, the merge that passes, the unchanged tree and the findings that still stand. Traces to G1, G2 and G3 as their test.

No change lacks a trace, and no commit carries a `Pattern-Departure:` trailer.

**Decisions and the changes that build each:**
- **G1:** C1, C3, C4 and C6, but only at the loom shedrecipe verify gate. Several other verify steps of the run are left unbuilt; see finding 1.
- **G2:** C3 and C6.
- **G3:** C2, C3 and C6.
- **G4:** held. `verifytree` and `lym gate test` are untouched and still never merge. The merge sits in the run's own gate step, which G1 asks for. This is not a finding.

**Finding 1**
- **Severity / class:** BLOCKING, scope.
- **Location:** `internal/shedrecipe/entries_gate.go:314`, the only verify site the diff wires.
- **Summary:** G1 asks for the merge at every verify step of the run, but other verify steps of the run still halt on a budget-only result with no merge attempt.
- **Evidence:** these sites still halt that way:
  - `internal/websterengine/verifygate.go:533-536` (`failBudget` is Terminal) and `:607`, `:650` (the implementer's verify gate).
  - `internal/landingshed/verifygate.go:539` and `:561-562` (the PR-Review gate halts `LandingStopPrefix` with `BudgetAdvice`, which is the "send the run back to merge" way forward).
  - `internal/weaverengine/verify.go:227-228` and `internal/weaverengine/strand.go:194-195`.
  - The guard pass, which `internal/shedrecipe/entries_gatefixer.go:191` builds with a nil merge.
- **Why the summary does not settle it:** its `## Design decisions` declines the implementer's sites, and its one-line note says the guard pass takes no merge. That account is the writer's own claim, not a ruling or an `Added after Discussion` entry. It says nothing about the PR-Review or weaver sites.
- **Fix:** either extend the merge-and-rerun to each remaining run verify site, or have the parent record the narrowing. For the PR-Review gate inside Finalize's flow, the parent lock interplay needs judging. A single finding covers the method, per the rubric's enumeration rule.

Tool calls:
1. One bash call read the budget-only branches of `websterengine/verifygate.go` (`failBudget`), `webstercli/verify.go`, `landingshed/verifygate.go` (the PR-Review gate), `weaverengine/verify.go` and `weaverengine/strand.go`. My context held only their grep line numbers, not what each branch does.

I created no throwaway repository.
